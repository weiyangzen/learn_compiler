# Research: sources/coccinelle/bundles/pcre2/pcre2-ocaml/lib/config/Makefile

## Purpose
Very small build helper for the PCRE2 library's configurator subdirectory.

## Important APIs/Data Structures
- `TARGETS = discover.bc`.
- Targets: `all` and `clean`.

## Control Flow
`all` builds the configurator executable with Dune; `clean` removes Dune artifacts.

## Dependencies
Depends on Dune and the `discover.ml` configurator program.

## Integration Points
Used when developers need to build or inspect the configuration helper independently from the full library.

## Risks
Minimal logic; any real risk is delegated to Dune or `discover.ml`.

## Test/Build Signals
Building `discover.bc` successfully is the only direct signal.
