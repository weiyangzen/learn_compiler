# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/slr.ml

## Purpose
This module derives an SLR(1) view of Menhir's LR(0) automaton and reports whether the grammar has SLR conflicts.

## Important APIs/Data Structures
- `make_slr_state : Lr0.node -> Lr0.concretelr1state` rebuilds a closed item set whose lookahead sets are replaced with FOLLOW sets.
- Helper functions `reductions`, `transitions`, and `domain` summarize reduce actions and terminal shifts for a state.
- `state_is_ok` checks for shift/reduce and reduce/reduce conflicts.
- `count_slr_violations` scans every LR(0) state, and `check` reports the result through `Error.logG`.

## Control Flow
- `make_slr_state` starts from `Lr0.items`, lifts them to fake LR(1) items with empty lookahead, closes them via `Lr0.closure`, then rewrites each item's lookahead set to `Analysis.follow nt`.
- `reductions` folds reduce items into a `TerminalMap` of production lists, while `transitions` extracts terminal shift targets.
- `state_is_ok` rejects any overlap between shift terminals and reduction terminals, then rejects any terminal mapped to multiple productions.
- `count_slr_violations` iterates `0 .. Lr0.n - 1`, builds each SLR state, increments a counter on conflict, and optionally dumps the offending state.

## Dependencies
- Opens `Grammar` and relies on `Lr0`, `Item`, `Analysis`, `TerminalSet`, `TerminalMap`, and `Error`.
- Uses `Printf` and `stderr` only for the internal `tell_me_everything` diagnostic path.

## Integration Points
- This is an analysis side-path; comments explicitly say Menhir does not use SLR construction to build parsers.
- The exported `check` function fits into diagnostic logging flows controlled by grammar log level.

## Risks
- The implementation intentionally reconstructs closure information in a somewhat indirect way; comments call it "ugly and naive", so future changes to LR item APIs could silently invalidate assumptions.
- Conflict detection assumes that multiple reductions for one terminal always imply a reduce/reduce conflict and that FOLLOW sets are the correct SLR approximation.
- The module duplicates helper logic from `Lr1`/`Lr0`, which increases drift risk.

## Test/Build Signals
- There are sanity assertions, such as verifying the fake lookahead set is a subset of the computed FOLLOW set.
- Diagnostic output is observational: the main contract is whether `check` logs "grammar is SLR(1)" versus a conflict count.
- Because this is analysis-only code, regression value comes from cross-checking known grammars rather than standalone unit tests.
