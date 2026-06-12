# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/back.mli

## Purpose
This interface intentionally exposes no API and documents `back.ml` as a side-effecting backend driver module.

## Important APIs/Data Structures
- No values or types are exported.

## Control Flow
The design implies that simply linking or evaluating `Back` runs the backend pipeline through top-level effects.

## Dependencies
None are declared in the signature, because the module is not meant to be used as a library surface.

## Integration Points
This sits at the executable boundary of Menhir’s compiler pipeline rather than the reusable library boundary.

## Risks
Because nothing is exported, all behavior is implicit in top-level initialization, which can make reuse and testing less granular.

## Test/Build Signals
The best signal is executable-level behavior: loading the module in the compiler binary should run backend work exactly once with the current settings.
