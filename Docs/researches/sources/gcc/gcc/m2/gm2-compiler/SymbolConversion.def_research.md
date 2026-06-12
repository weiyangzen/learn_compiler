# Research: sources/gcc/gcc/m2/gm2-compiler/SymbolConversion.def

## Purpose
`SymbolConversion.def` declares the bridge between GNU Modula-2 symbol IDs and GCC `tree` nodes. It is the semantic handoff layer that lets front-end symbol-table entries map to backend declarations, expressions, or placeholder states.

## Important APIs/Data Structures
- Forward mapping: `Mod2Gcc`, `AddModGcc`, `RemoveMod2Gcc`.
- Reverse mapping: `Gcc2Mod`.
- Presence/state APIs: `GccKnowsAbout`, `AddTemporaryKnown`, `RemoveTemporaryKnown`, `Poison`.
- Data types: `gcctypes.tree` and `SYSTEM.WORD`.

## Control Flow
The interface implies this lifecycle:
1. Front-end code creates or discovers a Modula-2 symbol.
2. Backend declaration/codegen code associates it with a GCC `tree` via `AddModGcc`.
3. Lookups go in either direction with `Mod2Gcc` and `Gcc2Mod`.
4. Temporary-known markers cover transient backend awareness before a stable mapping exists.
5. `Poison` marks invalid symbols defensively, likely for debugging or stale-entry detection.

## Dependencies
- Hard dependency on `gcctypes.tree`, so this module sits directly on the GCC bridge boundary.
- Callers are likely symbol-table management, declaration emission, and code generation modules.

## Integration Points
- Core integration point between semantic symbols and GCC IR.
- Reverse lookup support means backend callbacks or diagnostics can recover front-end symbol identities.
- Temporary-known APIs suggest interaction with multi-phase declaration emission where backend state exists before final mapping.

## Risks
- Bidirectional mapping must stay synchronized; stale removal on one side would produce hard-to-debug backend mismatches.
- `Poison` indicates the implementation likely guards against use-after-removal or partially initialized mappings.
- Because symbol IDs are numeric, accidental reuse could be dangerous if cleanup is incomplete.

## Test/Build Signals
- The interface is small but critical; regressions would appear as wrong declarations, duplicate backend nodes, or stale mappings during codegen.
- Build compatibility depends on matching GCC `tree` usage in the implementation and all bridge consumers.
