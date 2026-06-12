# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/.github/scripts/build-dune.sh

## Purpose
`build-dune.sh` is the CI entry point for validating the `stdcompat` package through its Dune build path.

## Important APIs/Data Structures
- Commands executed:
  `opam install --yes dune`
  `dune build --ignore-promoted-rules`
  `dune runtest`

## Control Flow
- `set -e` makes the script stop on the first failing command.
- It installs Dune into the active opam environment, builds the project while ignoring promoted-rule drift, then runs the Dune test suite.

## Dependencies
- `opam`, `dune`, and a prepared OCaml switch.
- Dune files in the repository, including generated rules that the build expects to exist.

## Integration Points
- Invoked from `.github/workflows/main.yml` through `build-${builder}.sh` when the matrix builder is `dune`.
- Complements the Autotools/Make-based CI scripts by covering the alternative build system.

## Risks
- The script assumes Dune installation is safe and reproducible inside CI.
- `--ignore-promoted-rules` reduces noise from generated-file promotion but can mask drift that another workflow must catch separately.

## Test/Build Signals
- Provides both a build signal (`dune build`) and a test signal (`dune runtest`).
- Its existence indicates `stdcompat` supports a first-class Dune workflow in addition to generated Makefiles.
