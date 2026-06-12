# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/.github/scripts/build-in-docker.sh

## Purpose
`build-in-docker.sh` is a small wrapper for running one of the other CI build scripts inside a container after switching to a requested OCaml compiler version.

## Important APIs/Data Structures
- Positional parameters:
  `$1` as `ocaml_compiler`,
  `$2` as `builder`.
- Commands:
  `opam switch "$ocaml_compiler"`
  `eval $(opam env)`
  `sh -exc ".github/scripts/build-\"$builder\".sh"`

## Control Flow
- `set -e` stops on failure.
- The script changes the active opam switch, refreshes environment variables for that switch, then dispatches to one of the builder-specific scripts.

## Dependencies
- `opam` with the requested switch available or creatable.
- Builder scripts matching the `build-<builder>.sh` naming convention.

## Integration Points
- Referenced by the commented-out container-based job in `.github/workflows/main.yml`.
- Lets the workflow reuse the same `dune`, `make`, and `make-no-magic` logic inside a specialized Docker image.

## Risks
- `eval $(opam env)` is shell-fragile if opam output format changes unexpectedly.
- The builder name is interpolated into a script path, so only expected matrix values are safe.

## Test/Build Signals
- This script is dispatch glue; its signal is whether it can successfully switch compilers and hand off to another build script.
