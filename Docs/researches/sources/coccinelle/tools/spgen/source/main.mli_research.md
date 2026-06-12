# Research: sources/coccinelle/tools/spgen/source/main.mli

## Purpose
This file is intentionally empty, so `main.ml` does not publish a separate module interface.

## Important APIs/Data Structures
- No values, types, or signatures are declared.

## Control Flow
There is no control flow here; OCaml will infer `Main`’s exposed surface directly from `main.ml`.

## Dependencies
None in the file itself.

## Integration Points
The absence of an `.mli` means the CLI entry point is not curated through a restrictive interface, unlike most of the other `spgen` modules.

## Risks
An empty interface file can be surprising to maintainers because it signals “no explicit contract” while still existing in the source tree. API drift from `main.ml` is unconstrained at the interface level.

## Test/Build Signals
The only signal is successful compilation of `main.ml` and any modules that reference it.
