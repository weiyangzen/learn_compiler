# Research: sources/bison/src/lalr.c

## Purpose
This file computes LALR(1) lookahead information on top of the LR(0) automaton. It builds goto indexing tables, derives read/include/lookback relations, propagates follow sets through relation-graph closure, assigns per-reduction lookahead bitsets, and supports state-number compaction after unreachable-state removal.

## Important APIs/Data Structures
Global outputs are `goto_map`, `ngotos`, `from_state`, `to_state`, and `goto_follows`. Private structures include `goto_list` for linked lookback edges, the `LA` bitset matrix for reduction lookaheads, and relation arrays `includes` and `lookback`. Public APIs are `lalr`, `initialize_LA`, `set_goto_map`, `lalr_update_state_numbers`, and `lalr_free`.

## Control Flow
`set_goto_map` first counts gotos by nonterminal, computes contiguous ranges per nonterminal, then fills `from_state` and `to_state`. `initialize_goto_follows` seeds follow sets from shifts out of goto destinations and then propagates nullable successor relations through `relation_digraph`. `build_relations` constructs include and lookback relationships by walking grammar derivations and state paths. `compute_follows` folds include edges into `goto_follows`, and `compute_lookaheads` ORs follow sets into each reduction lookahead row in `LA`. `lalr()` orchestrates those steps and tracing. `lalr_update_state_numbers` compacts goto tables after state deletion.

## Dependencies
The implementation depends on `derives.h`, `gram.h`, `lr0.h`, `muscle-tab.h`, `nullable.h`, `reader.h`, `relation.h`, and `symtab.h`, plus bitset libraries. It also reads `%define lr.default-reduction` through the muscle table.

## Integration Points
`main.c` invokes LALR indirectly through `ielr()`. `graphviz.c` and conflict/reporting code rely on the lookahead sets eventually attached to each state's reductions. Canonical LR and IELR both reuse `set_goto_map` and other infrastructure, even when they replace plain LALR's state compatibility rules.

## Risks
The algorithm relies on sorted goto ranges and binary search in `map_goto`, so any violation of ordering invariants in transition construction would break it. Memory ownership is phase-local but spread across several global pointers; callers must free or rebuild structures in the right order. Correctness also depends on subtle consistency semantics in `state_lookaheads_count`, especially around default reductions and the accept state.

## Test/Build Signals
`local.mk` builds this file into the main executable. Trace modes `trace_automaton` and `trace_sets` expose goto maps, follows, lookbacks, and final lookaheads, which are the primary debugging signals. End-to-end parser generation and conflict computation are the real validation path.
