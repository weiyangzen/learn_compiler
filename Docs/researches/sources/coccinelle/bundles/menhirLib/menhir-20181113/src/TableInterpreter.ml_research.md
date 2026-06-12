# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/TableInterpreter.ml

## Purpose
This module adapts generated compressed parsing tables to the `EngineTypes.TABLE` interface expected by Menhir's generic LR engine.

## Important APIs/Data Structures
- `MakeEngineTable (T : TableFormat.TABLES)` is the only entry point.
- Exposed runtime types are concrete integers for `state`, `terminal`, `nonterminal`, and `production`, with `Obj.t` as `semantic_value`.
- Key helpers include `default_reduction`, `action`, `goto_nt`, `goto_prod`, `maybe_goto_nt`, `semantic_action`, and `may_reduce`.
- Nested `Log` exposes trace-aware logging hooks.

## Control Flow
The functor decodes one-dimensional and row-displaced two-dimensional tables. `default_reduction` decides whether to reduce without consulting lookahead. Otherwise `action` checks the error bitmap, decodes the packed opcode, and dispatches to shift/reduce/fail continuations. `may_reduce` is a slower reflective helper that scans terminals to answer error-recovery questions. Logging functions become no-ops unless `T.trace` is present.

## Dependencies
It depends on `TableFormat.TABLES`, `PackedIntArray`, `RowDisplacement`, `EngineTypes`, and `Lexing.position` fields used in trace output.

## Integration Points
Generated parsers invoke this functor to obtain the runtime table object passed into `Engine.Make`. The `Error` exception is aliased from the generated parser module so semantic actions and engine code share the same exception identity.

## Risks
The module trusts table encodings heavily and uses assertions for impossible cases. `semantic_action` indexing is intentionally offset by `T.start`; any generator/runtime mismatch here would be catastrophic. `may_reduce` is correct but potentially expensive because it scans a row instead of using a dedicated bitmap.

## Test/Build Signals
Useful signals are: default reductions skip token access, `shift/discard` versus `shift/nodiscard` opcodes differ only by the discard flag, `maybe_goto_nt` returns `None` on zero codes, and trace mode emits readable state/token transitions without changing parsing semantics.
