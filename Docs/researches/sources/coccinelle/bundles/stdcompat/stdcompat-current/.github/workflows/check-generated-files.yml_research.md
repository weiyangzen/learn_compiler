# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/.github/workflows/check-generated-files.yml

## Purpose
This GitHub Actions workflow runs the generated-file consistency check across multiple OCaml compilers and operating systems.

## Important APIs/Data Structures
- Trigger conditions:
  pushes to `main`,
  pull request events `opened`, `synchronize`, `reopened`, `labeled`, `unlabeled`.
- Jobs:
  `build-ubuntu` matrix over OCaml 4.11.x through 5.3.x.
  `build-macos-and-windows` matrix over macOS and Windows with OCaml 4.14.x through 5.2.x.
- Uses `actions/checkout@v4` and `ocaml/setup-ocaml@v3`.
- Final run step executes `.github/scripts/check-generated-files.sh` via `opam exec`.

## Control Flow
- On each trigger, both jobs expand their matrices.
- Each job checks out the repo, installs the selected OCaml compiler via `setup-ocaml`, then runs the generated-file verification script inside the opam environment.
- `fail-fast: false` keeps one failing matrix leg from cancelling the rest.

## Dependencies
- GitHub Actions runners for Ubuntu, macOS, and Windows.
- `ocaml/setup-ocaml` action.
- Local script `.github/scripts/check-generated-files.sh`.

## Integration Points
- Operationally binds the script-level generation drift check into CI policy.
- The OS/compiler matrix implies generated files should be stable across a wide compatibility range.

## Risks
- Cross-platform path or line-ending differences could cause diffs even when logical content is correct.
- The workflow may lag the main build matrix slightly; for example the macOS/Windows matrix stops at OCaml 5.2.x while `main.yml` includes 5.3.x.

## Test/Build Signals
- Produces a CI signal specifically about generated artifact reproducibility and repository hygiene.
