# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/.github/scripts/build-make-no-magic.sh

## Purpose
`build-make-no-magic.sh` validates the Autotools/Make build path with `--disable-magic`, exercising a configuration variant that avoids OCaml `Obj.magic`-style compatibility generation.

## Important APIs/Data Structures
- Commands:
  `./configure --disable-magic`
  `make`
  `make test`

## Control Flow
- `set -e` enforces fail-fast behavior.
- The script configures the project in no-magic mode, builds it, then runs the Make-based test target.

## Dependencies
- Generated `configure` script and Makefile templates.
- A working C/OCaml build toolchain.

## Integration Points
- Invoked by `main.yml` when `builder` is `make-no-magic`.
- Complements the regular Make path to catch configuration-sensitive regressions.

## Risks
- Configuration-specific code generation differences can make this path diverge from the default build unexpectedly.
- The script does not run cleanup, so stale build artifacts between CI steps would be problematic if the environment were reused.

## Test/Build Signals
- Provides configure, compile, and `make test` coverage for the `--disable-magic` variant.
