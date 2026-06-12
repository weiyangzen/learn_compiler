# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/InspectionTableInterpreter.ml

## Purpose
Builds typed symbol and inspection services over packed generated parser tables, including the advanced `feed` operation used for parser-state manipulation.

## Important APIs/data structures
`Symbols` defines typed terminals/nonterminals and existential `xsymbol`. `Make(TT)(IT)(ET)(E)` decodes packed arrays into inspection primitives. Important helpers include `decode_symbol`, `read_packed_linearized`, `incoming_symbol`, `lhs`, `rhs`, `items`, `nullable`, `first`, and `feed`.

## Control flow
Most exported functions are table decoders: map packed integers to symbols, productions, or LR items. `incoming_symbol` and integer conversion helpers rely on representation-level casts with runtime assertions. The `feed` family checks whether a terminal or nonterminal transition exists from the current engine environment, then pushes a stack cell and updates `env.current`; terminal feeding uses `ET.action`, nonterminal feeding uses `ET.maybe_goto_nt`.

## Dependencies
Depends on `TableFormat.TABLES`, `InspectionTableFormat.TABLES`, `PackedIntArray`, `LinearizedArray`, `EngineTypes`, and an engine-environment carrier `E`. It uses `Obj.magic`/`Obj.repr` to bridge typed inspection symbols with table encodings.

## Integration points
Implements the `IncrementalEngine.INSPECTION` interface promised to generated parsers in inspection mode. It complements `Engine.ml`, which owns the runtime checkpoint logic but cannot type `feed` safely on its own.

## Risks
Type safety depends on generator/runtime layout agreement for terminals, nonterminals, and states. `feed` can inject arbitrary semantic values into the stack if callers circumvent the typed API. Any table-format drift breaks decoding.

## Test/build signals
Build-time signal is successful generation and compilation of inspection-enabled parsers. Runtime signal is consistent stack inspection, item decoding, and recovery behavior using `feed`.
