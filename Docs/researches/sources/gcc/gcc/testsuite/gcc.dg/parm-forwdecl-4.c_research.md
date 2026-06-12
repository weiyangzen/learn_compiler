# Research: sources/gcc/gcc/testsuite/gcc.dg/parm-forwdecl-4.c

## Purpose
Checks that valid forward parameter declarations do not spuriously trigger `-Wredundant-decls`.

## Important APIs/Data Structures
- This file relies on small declarations, directives, and helper symbols rather than a large API surface.

## Control Flow
This is a `compile`-time parser or declaration-semantics regression. The body exists only to present the front end with malformed syntax, nonstandard prototypes, or declaration edge cases, and the inline directives define the expected recovery behavior.

## Dependencies
- Key harness options: `-Wredundant-decls`.

## Integration Points
- Integration point: parser recovery, old-style declaration handling, or prototype/type-mismatch diagnostics in the C front end.

## Risks
- The file is small, but its contract is still bound to the DejaGNU harness and the exact front-end behavior it encodes.

## Test/Build Signals
- Harness mode: `compile`.
