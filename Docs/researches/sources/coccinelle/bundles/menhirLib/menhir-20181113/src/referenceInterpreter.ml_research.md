# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/referenceInterpreter.ml

## Purpose
This module builds a reference interpreter for Menhir’s LR automaton. It can parse token streams into `Cst.cst` trees and also validate error paths for generated diagnostic sentences.

## Important APIs/Data Structures
- Internal module `T` adapts `Grammar`, `Lr1`, `Default`, and `Cst` data to `MenhirLib.Engine.Make`.
- Key types exposed later are `spurious_reduction`, `target`, and `check_error_path_outcome`.
- Core engine hooks include `default_reduction`, `action`, `goto_nt`, `semantic_action`, `may_reduce`, and optional logging functions under `Log`.
- Public entry points are `interpret` and `check_error_path`.

## Control Flow
- `T.action` prefers shifts, falling back to reductions, then failure; it distinguishes `ShiftDiscard` versus `ShiftNoDiscard` using default reductions on `#`.
- `T.semantic_action` pops `Production.length prod` stack cells, collects semantic values and positions, and rebuilds a `CstNonTerminal`.
- `interpret` instantiates `MenhirLib.Engine.Make` with `T` and simply invokes `entry`, returning `Some cst` or `None` on `T.Error`.
- `check_error_path` instead drives the incremental API manually, feeding a fixed token list and tracking “spurious reductions” that occur after the last token has been requested.

## Dependencies
- Opens `Grammar` and `Cst`.
- Depends heavily on `Lr1`, `Default`, `Production`, `TerminalMap`, `TerminalSet`, `SymbolMap`, and `MenhirLib.Engine`.
- Uses `Lexing.dummy_pos` in the synthetic error-path checker.

## Integration Points
- Provides a specification-oriented parser execution path that higher-level tools can compare against generated parsers.
- `check_error_path` is used by error-analysis workflows such as `LRijkstra`, `--interpret-error`, and error-message compilation features.
- Logging hooks align with Menhir trace/debug modes without changing parser semantics.

## Risks
- The interpreter assumes grammar and automaton tables are internally consistent; several “should not happen” cases end in `assert false`.
- Error-path checking uses dummy positions and focuses on control flow, not source-location fidelity.
- Spurious reduction detection is subtle and tied to default-reduction semantics; backend changes could invalidate its assumptions.

## Test/Build Signals
- Comments explicitly position this as a reference engine and debugging aid.
- The custom incremental loop in `check_error_path` exercises engine checkpoints directly, which is a strong signal that this module supports regression validation of parser/error behavior.
