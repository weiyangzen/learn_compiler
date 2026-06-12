# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/examples/Makefile

## Purpose
Build helper for the example programs shipped with the PCRE2 OCaml binding.

## Important APIs/Data Structures
- `TARGETS` expands to bytecode targets for `cloc`, `count_hash`, `dfa_restart`, `pcre2grep`, and `subst`.
- Targets: `all` and `clean`.

## Control Flow
`all` asks Dune to build the five example executables. `clean` delegates to `dune clean`.

## Dependencies
Depends on Dune and the example dune definitions.

## Integration Points
Provides a narrow entrypoint for building only the examples rather than the whole project.

## Risks
Minimal logic means most risk lies in dune metadata changes or missing dependencies rather than in this file.

## Test/Build Signals
Successful construction of the listed `.bc` executables is the build signal. There is no dedicated example test target.
