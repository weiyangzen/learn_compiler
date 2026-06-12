# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/TableInterpreter.mli

## Purpose
This interface declares the thin decoding layer that turns generated table modules into an `EngineTypes.TABLE`.

## Important APIs/Data Structures
- `module MakeEngineTable (T : TableFormat.TABLES)` returns an `EngineTypes.TABLE` with concrete integer-backed state and symbol types and `Obj.t` semantic values.
- The signature fixes representation choices: `state = int`, `production = int`, `terminal = int`, `nonterminal = int`.

## Control Flow
The interface hides all decoding details but makes clear that the generated parser invokes the functor, not end users directly.

## Dependencies
It depends on `TableFormat.TABLES` and `EngineTypes.TABLE`.

## Integration Points
This is part of `MenhirLib`, specifically the runtime path for table-based backends. Generated parsers rely on it to bridge code-generation-time tables to the generic engine.

## Risks
Because the interface erases semantic values to `Obj.t`, correctness depends on exact agreement between generated semantic actions and engine stack conventions.

## Test/Build Signals
Integration tests should confirm that a generated table module can instantiate the functor and satisfy `Engine.Make`, including correct exception identity for parser-local `Error`.
