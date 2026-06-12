# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/interface.mli

## Purpose
Publishes the small public subset of parser-interface-generation helpers needed by other modules.

## Important APIs/Data Structures
- `excname`, `excdef`.
- `entrytypescheme`.
- `interpreter`, `checkpoint`, `incremental`, `inspection`.
- `write`.

## Control Flow
The interface exposes naming and type-construction helpers plus the final `write` routine, implying reuse by modules that need consistent parser API naming without depending on the full implementation internals.

## Dependencies
Public types mention `IL` and `UnparameterizedSyntax`.

## Integration Points
`Infer` reuses `write`, and other code-generation modules can align on submodule names and checkpoint types through this signature.

## Risks
The signature only reveals a subset of generation helpers, so hidden implementation changes could still affect generated API layout indirectly.

## Test/Build Signals
Compile-time conformance and successful compilation of generated parser interfaces are the practical signals.
