# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/conflict.mli

## Purpose
This interface documents `conflict.ml` as a side-effecting module responsible for conflict explanation and related automaton post-processing.

## Important APIs/Data Structures
- No values or types are exported.

## Control Flow
Like `back.mli`, this signature implies module initialization performs the work rather than exposing callable functions.

## Dependencies
None are visible in the signature.

## Integration Points
The module belongs to the compiler pipeline stage that explains conflicts and then resolves remaining ones before backend generation.

## Risks
Because the behavior is only top-level side effects, users cannot call pieces selectively or test the derivation logic through a public API.

## Test/Build Signals
Executable-level tests should verify the presence and content of `.conflicts` output and the downstream automaton state after the module’s side effects run.
