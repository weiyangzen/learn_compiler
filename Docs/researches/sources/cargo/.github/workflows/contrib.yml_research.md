# Research: sources/cargo/.github/workflows/contrib.yml

## Purpose
This workflow builds and deploys Cargo's contributor documentation to GitHub Pages whenever `master` changes. It turns the `src/doc/contrib` mdBook into a published static site.

## Important APIs/Data Structures
- Top-level `concurrency` group `gh-pages` prevents overlapping Pages deploys.
- `MDBOOK_VERSION` environment variable centralizes the mdBook release being installed.
- Two jobs: `build` and `deploy`.
- Artifact upload uses `actions/upload-pages-artifact`, and deployment uses `actions/deploy-pages`.

## Control Flow
- On push to `master`, `build` checks out the repo, downloads mdBook, and adds it to `PATH`.
- The job builds `src/doc/contrib`, rearranges output into a `gh-pages` directory, then runs `ci/generate.py` to create redirect pages.
- The built site is uploaded as a Pages artifact.
- `deploy` waits on `build`, receives Pages-specific permissions, and publishes the artifact to the `github-pages` environment.

## Dependencies
- Depends on mdBook tarballs hosted on GitHub releases.
- Depends on `ci/generate.py` for redirect HTML generation.
- Depends on GitHub Pages deployment infrastructure and Pages permissions.

## Integration Points
- Couples contributor docs under `src/doc/contrib` with the shared redirect generator used elsewhere in Cargo docs hosting.
- Uses the repository's CI pipeline to keep external documentation synced with the default branch.

## Risks
- External download of mdBook can fail or drift if the pinned release disappears.
- Directory reshuffling in the build step is imperative shell logic; layout changes in the book output could break deploy packaging.

## Test/Build Signals
- `build` success proves the contributor mdBook renders cleanly.
- `deploy` success and the environment URL confirm publication to GitHub Pages.
