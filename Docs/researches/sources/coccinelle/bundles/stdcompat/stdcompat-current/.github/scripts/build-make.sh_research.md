# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/.github/scripts/build-make.sh

## Purpose
`build-make.sh` is the default Autotools/Make CI path for `stdcompat`.

## Important APIs/Data Structures
- Commands:
  `./configure`
  `make`
  `make test`

## Control Flow
- `set -e` stops execution on the first failure.
- The script runs a normal configure step, builds the project, and executes the Make-based test target.

## Dependencies
- Generated `configure` and `Makefile.in` artifacts.
- Standard OCaml and C build toolchain expected by the package.

## Integration Points
- Selected from `main.yml` when the builder matrix entry is `make`.
- Acts as the baseline comparator for `build-make-no-magic.sh` and `build-dune.sh`.

## Risks
- Any mismatch between generated configure artifacts and committed sources will surface here.
- The script assumes the source tree is already bootstrapped enough to run `./configure`.

## Test/Build Signals
- Emits the core Autotools build/test signal for the project: configure success, build success, and `make test` success.
