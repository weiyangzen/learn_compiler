# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/tableBackend.ml

## Purpose
This module is Menhir's table-based backend. It converts the analyzed grammar and LR automaton into an `IL.program` containing packed parsing tables, semantic-action code, runtime engine wiring, and optional inspection support.

## Important APIs/Data Structures
- `Run(T).program` is the exported product: an `IL.program` functorized over the grammar parameters.
- Table encoders include `encode_DefRed`, `encode_Reduce`, `encode_ShiftDiscard`, `encode_ShiftNoDiscard`, `encode_Goto`, `encode_symbol`, and `encode_bool`.
- Compression helpers include `marshal1`, `marshal11`, `linearize_and_marshal1`, `flatten_and_marshal11_list`, and `marshal2`, backed by `MenhirLib.PackedIntArray`, `LinearizedArray`, and `RowDisplacement`.
- Semantic-action generation is centered around `reducecellparams`, `reducecellcasts`, `reducebody`, and `semantic_action`.
- Generated table/value definitions include `action`, `goto`, `error`, `default_reduction`, `lhs`, `semantic_action`, `trace`, `token2terminal`, and `token2value`.
- Optional inspection support builds symbol GADTs and tables such as `terminal`, `nonterminal`, `lr0_incoming`, `rhs`, `lr0_core`, `lr0_items`, `nullable`, and `first`.

## Control Flow
- The backend first establishes naming conventions for `MenhirLib` runtime modules and stack-cell record fields.
- It then builds semantic-action bodies by destructuring uniform stack cells, casting `Obj.t` values back to grammar-specific types, binding position variables, evaluating the user action, and pushing a new stack cell.
- Table generation computes encoded action/goto/error/default-reduction matrices from `Lr1`, `Default`, `Production`, `Terminal`, and `Nonterminal`, then compresses them into packed string/int payloads.
- API generation adds monolithic entry points that call `entry`, incremental entry points that call `start`, and optional inspection modules when `Settings.inspection` is enabled.
- Finally, `program` assembles everything into nested `IL` structures: version guard, basics module, user preludes/postludes, the `Tables` module, the interpreter module, APIs, and optional inspection extensions.

## Dependencies
- Opens `CodeBits`, `Grammar`, `IL`, `Interface`, `Printf`, `TokenType`, `NonterminalType`, `CodePieces`, and later `UnparameterizedSyntax`.
- Reads global configuration from `Settings` and emits timing information through `Time.tick`.
- Depends heavily on grammar/automaton services such as `Lr0`, `Lr1`, `Default`, `Production`, `Terminal`, `Nonterminal`, `Analysis`, `SymbolMap`, and `TerminalMap`.
- Uses MenhirLib runtime compression and interpreter support modules by name in generated code.

## Integration Points
- This backend is selected when `Settings.table` is enabled and produces the parser artifact consumed at compile/link time.
- It shares token-type generation with `TokenType` and depends on symbol/nonterminal GADT helpers for inspection mode.
- The generated `IL.program` is meant to be pretty-printed by `Printer` into `.ml` output.

## Risks
- The module uses unsafe casts (`Obj.magic` via `EMagic`) and therefore adds an explicit `StaticVersion.require_XXXXXXXX` guard to avoid runtime/library mismatches.
- Several compact encodings depend on internal ordering of terminals, nonterminals, productions, and states; changes in upstream numbering contracts can silently corrupt tables.
- Compression helpers and `hole = 0` invariants are baked into action/goto/error packing, so mismatched sentinel assumptions would be catastrophic.
- Inspection mode conditionally emits additional tables and assumes `--inspection` implies `--table`, a coupling enforced elsewhere in `Settings`.

## Test/Build Signals
- The module logs table sizes and compression statistics via `Error.logC`, indicating a mature performance-monitoring path.
- There are numerous sanity assertions, such as `Terminal.sharp` being the last terminal and 1-bit packing for bitmaps.
- `Time.tick "Producing abstract syntax"` shows this module participates in coarse-grained build profiling.
- Because the output is an `IL.program`, the strongest end-to-end signal is successful pretty-printing, compilation, and runtime parsing with the generated tables.
