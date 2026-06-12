# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/.github/scripts/check-generated-files.sh

## Purpose
`check-generated-files.sh` verifies that committed generated files match what current generation steps would produce. It is a drift-detection script for the repository’s checked-in generated artifacts.

## Important APIs/Data Structures
- Commands:
  `opam install --yes dune`
  `dune build`
  `./configure`
  `git config user.email ...`
  `git config user.name ...`
  `git add -f \`cat _generated-files\``
  `git commit -m "Generated files as produced by configure"`
  moving `_build/default/$f` outputs into the working tree for each file listed in `_generated-files`
  `git diff`
- `_generated-files` is the critical manifest driving what is checked and staged.

## Control Flow
- The script installs Dune, builds the project, and runs `./configure` so both Dune-generated and configure-generated outputs exist.
- It stages and commits the generated-file set to create a clean comparison baseline inside the CI clone.
- It then copies Dune-built versions of the generated files from `_build/default` into the repository root and runs `git diff`.
- Because `set -e` is active, unexpected failures abort immediately; a non-empty `git diff` output becomes the actionable review artifact.

## Dependencies
- `opam`, `dune`, `git`, `configure`, and the `_generated-files` manifest.
- A writable git checkout where local commits are allowed in CI.

## Integration Points
- Run by `.github/workflows/check-generated-files.yml`.
- Complements the normal build workflows by ensuring committed generated sources stay synchronized with generators.

## Risks
- The script mutates git state heavily inside CI, so it assumes an isolated checkout.
- Backtick command substitution on `cat _generated-files` is older shell style and sensitive to whitespace in filenames.
- It relies on `_build/default/<file>` mirroring repository-relative paths exactly.

## Test/Build Signals
- This is a repository-consistency signal rather than a functional unit test.
- A clean diff means generated files are up to date; any diff indicates regeneration drift.
