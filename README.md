# Triplebit Apps repository

This repository builds and publishes `https://apps.triplebit.org`, the app repository that the
[Triplebit Apps client](https://github.com/triplebit/AppStore) downloads from.

It is modelled on GrapheneOS's [apps.grapheneos.org](https://github.com/GrapheneOS/apps.grapheneos.org).
`generate.py`, `compress-apks` and `process-static` are unmodified copies from upstream commit
`6ac35f32702b724fe5191cd94077ef120879332c`, under the MIT license in [`LICENSE`](LICENSE).

## How it works

The [Publish](.github/workflows/publish.yml) workflow rebuilds the whole site from scratch on every run:

1. `scripts/fetch-apks` downloads each release APK named by a `release.toml` and checks it against
   its pinned SHA-256.
2. `./generate.py` hashes, compresses and describes everything in `apps/metadata.1.json`.
3. `scripts/check-metadata` checks that JSON against what the client's parser requires.
4. `./process-static` assembles the site, which is then trimmed to what the client fetches
   (`<apk>.br`, `<apk>.idsig`, icons and the metadata) and the files from `static/`.
5. A separate `sign` job treats that site as untrusted. It fetches the pinned files again, and
   `scripts/check-pins` refuses the site unless it is exactly what the committed files produce:
   every value in the metadata must be committed, pinned or recomputed there, and every file is
   compared by hash. It then writes the metadata again from those same sources, with its own
   clock, so no byte from the build is signed. That JSON is checked like in step 3, signed with
   the signify key from 1Password, and the result verified against the committed `apps.0.pub`.
6. A third job deploys the site to GitHub Pages.

Pull requests run only the first four steps. A push to `main` runs all six. Every run starts with
`scripts/test-check-pins`, which tests the check in step 5 on a made-up package.

The [Import release](.github/workflows/import-release.yml) workflow adds an app release: it
verifies the release's attestation and signing certificate, pins the APK and opens a pull request.

| File | Where | Read by |
| --- | --- | --- |
| `common-props.toml` | `apps/packages/<package>/` | `generate.py`, which copies every key into the signed metadata; `import-release` (for `signatures`); `check-pins` |
| `source.toml` | `apps/packages/<package>/` | `import-release` only: the GitHub repository, the asset name and the workflow that must have attested it |
| `icon.webp` (optional) | `apps/packages/<package>/` | `generate.py` and `check-pins`, and published for the client |
| `channel.toml` | `apps/packages/<package>/<versionCode>/` | `generate.py`, `fetch-apks`, `check-pins`, and `import-release`, which also rewrites it when it retires a version |
| `release.toml` | `apps/packages/<package>/<versionCode>/` | `fetch-apks` and `check-pins`: the APK's URL and SHA-256, the `.idsig`'s if there is one, and what the APK declares (version name, label, minimum SDK, ABIs) |

## Adding an app

1. Create `apps/packages/<package>/common-props.toml` with `signatures`, `source`, `description`
   and, for an app that is also distributed elsewhere, `requestUpdateOwnership = false`. Copy an
   existing package's file. `source` is the category the client lists the app under: `Triplebit`,
   `PrivacyGuides`, `JonahAragon`, `Mirror` or `Other`. A new one needs a client release that knows it first, and a
   line in `SOURCES` in `scripts/check-metadata`.
2. Take the signing certificate's SHA-256 from the developer's own published fingerprint (a
   website, README or signed release notes). Write it as lowercase hex without colons.
3. Create `apps/packages/<package>/source.toml` with `repo`, `asset` (the release asset name, with
   `{tag}` where the tag goes) and `signer_workflow` (the workflow that attests the release, as
   `owner/repo/path/to/workflow.yml`).
4. Add the package name to the `package` choices in `import-release.yml`.
5. Merge that, then import the first release.

A package with no version directories is published without variants, and the client skips it.

F-Droid, Aurora Store and the GrapheneOS App Store publish no GitHub attestation, so they have no
`source.toml` and `import-release` cannot import them. Their `release.toml` is written by hand.

## Removing a version or an app

To remove a version, delete its `<versionCode>` directory and merge. If it was the live version,
first mark the previous one `channel = "stable"` again or the app disappears from the store.

To remove an app, delete its `apps/packages/<package>` directory and its entry in
`import-release.yml`, and merge. Installed copies stay installed but no longer receive updates.

## Limits of our fork

We currently publish to GitHub Pages which limits us in some ways, in the future we intend to publish
this repository to our own servers where we will have extra control (especially over certificate pinning)

- Only one live version per package. `generate.py` makes delta patches between two live versions with a
  tool called `ina`, which this repository does not build, so `fetch-apks` refuses a second live
  version. That rules out beta and alpha channels and delta updates for now.
- Single-APK releases only. Split APKs are not supported.
- GitHub Pages limits the site to 1 GB and has a soft bandwidth limit of 100 GB per month. Pages
  responses are also cached for ten minutes, so publishing can take ten minutes to reach clients.
- TLS certificate pinning is not used, because GitHub controls the certificate. The metadata
  signature is what clients trust.
