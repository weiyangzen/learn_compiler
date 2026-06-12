# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/Makefile

## Purpose
Top-level upstream build orchestration for the PCRE2 OCaml binding using Dune, plus generation of `compile_commands.json` inside `lib`.

## Important APIs/Data Structures
- Targets: `all`, `test`, `clean`, and `doc`.
- `all` builds `@install` and then runs `make -C lib compile_commands.json`.
- `test` extends `all` with `@runtest`.

## Control Flow
Builds and tests are delegated to Dune, with an extra post-step in `lib` to emit C compilation metadata for tooling.

## Dependencies
Depends on Dune and the `lib/Makefile` helper target for compilation database generation.

## Integration Points
Useful both as a standalone upstream entrypoint and as documentation of how the package expects to be built and tested.

## Risks
The additional `compile_commands.json` step assumes `dune-compiledb`-style tooling is available indirectly through the lib Makefile workflow.

## Test/Build Signals
`make test` is the principal signal, since it runs `@install` and `@runtest`. `make doc` provides the documentation-build signal.
