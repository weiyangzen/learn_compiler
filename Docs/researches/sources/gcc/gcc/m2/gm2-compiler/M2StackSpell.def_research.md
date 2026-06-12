# Research: sources/gcc/gcc/m2/gm2-compiler/M2StackSpell.def

## Purpose
`M2StackSpell` provides spelling-hint and field-resolution support using a stack of visible scopes. It appears to back typo suggestions and record-field lookup, especially in nested scope and `WITH` contexts.

## Important APIs/data structures
The main operations are `Push(sym)` and `Pop` for maintaining the active spelling scope stack, `GetSpellHint(unknown)` and `GetDefModuleSpellHint(defimp)` for suggestion generation, and `GetRecordField(tokno, record, fieldName)` for field lookup with error generation on failure. Strings are returned as `DynamicStrings.String`, and names use `NameKey.Name`.

## Control flow
Semantic code pushes scopes or record-with contexts as visibility changes, performs hint or lookup queries while that scope is active, then pops the scope when leaving it. Field lookup is a combined query-and-diagnose operation rather than a silent probe.

## Dependencies
The interface depends on `DynamicStrings.String` and `NameKey.Name`. Hidden dependencies include symbol-table visibility, record layout metadata, and the diagnostic subsystem.

## Integration points
This module integrates with name resolution, typo diagnostics, `WITH` statement handling, and module import/name matching. Its definition-module-specific hint path shows a direct role in import/use-site diagnostics.

## Risks
The stack discipline must match scope entry/exit exactly. A missed `Pop` or wrong pushed symbol kind would corrupt later suggestion quality or field lookup behavior.

## Test/build signals
The interface exposes clear scope-stack behavior plus two distinct hint-generation paths. Useful validation includes typo hints in nested scopes, `WITH`-based field discovery, and graceful `NIL`/error behavior when no definition-module hint exists.
