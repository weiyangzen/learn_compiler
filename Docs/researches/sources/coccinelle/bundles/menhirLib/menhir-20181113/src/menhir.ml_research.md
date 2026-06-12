# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/menhir.ml

## Purpose
`menhir.ml` is the top-level main-program stub for this source tree. Its only job here is to force linkage with `Back`, where the actual program logic lives.

## Important APIs/data structures
It defines `module B = Back` and nothing else. The comment calls this an artificial dependency.

## Control flow
There is no runtime logic in this file beyond module initialization side effects triggered by linking `Back`.

## Dependencies
The sole dependency is `Back`.

## Integration points
Build systems and the final executable entry point depend on this file to pull in the real backend/main program code. It is effectively a link-time anchor.

## Risks
Because it is intentionally minimal, its only real risk is hiding control flow from readers; actual startup behavior is elsewhere. Renaming or reorganizing `Back` without updating this stub would break the executable.

## Test/build signals
The main signal is successful linking of the Menhir executable. There are no local logic tests to perform here.
