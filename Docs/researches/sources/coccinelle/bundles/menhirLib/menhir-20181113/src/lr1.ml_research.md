# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/lr1.ml

## Purpose
`lr1.ml` constructs Menhir’s merged LR(1) automaton using Pager-style on-the-fly state merging, records conflicts, resolves some of them immediately via precedence, and exposes the final automaton plus post-processing operations such as default conflict resolution and extra error reductions.

## Important APIs/data structures
Each `node` stores mutable `state : Lr0.lr1state`, outgoing `transitions`, `reductions`, `conflict_tokens`, reverse `predecessors`, a transient `mark`, and `forbid_default_reduction`. Public structures include `Node`, `NodeSet`, `NodeMap`, `entry`, `fold_entry`, `entry_of_nt`, `nt_of_entry`, traversal APIs, `targets`, `conflicts`, `reverse_dfs`, `default_conflict_resolution`, `extra_reductions`, and `production_where`.

## Control flow
The module starts with `Slr.check()`, creates LR(1) start nodes from `Lr0.entry`, and uses a queue to materialize transitions. `materialize` classifies proposed targets as subsumed, compatible, or new according to the configured construction mode, and `grow/grow_successors` eagerly propagates enlarged states through already-decided transitions. A later DFS numbers reachable nodes, builds reduction tables, attempts priority-based silent resolution of some shift/reduce conflicts, records predecessors, and accumulates conflict statistics. Post-construction passes dump the automaton if requested, compute reachability helpers, apply deterministic default conflict resolution, compute reducible-production locations, warn about never-reduced productions, and optionally inject `%on_error_reduce` behavior.

## Dependencies
This module depends on `Grammar`, `Lr0`, `Production`, `Precedence`, `OnErrorReduce`, `Mark`, `Misc`, `Settings`, `Error`, `Time`, and diagnostics utilities.

## Integration points
Conflict explanation uses `conflicts`, `reverse_dfs`, and `production_where`. Backends consume transitions, reductions, numbering, and `invert`. Default-reduction logic and `%on_error_reduce` handling affect generated parser behavior directly. `lr1partial.ml` depends on the merged automaton as a “shadow” target.

## Risks
This file is a dense mix of parser-theory invariants and mutable graph algorithms. Subtle ordering guarantees matter: transitions must be explicit before growth, conflict suppression can make states unreachable, and post-resolution `production_where` must not be queried too early. Changes here can alter correctness, parser size, ambiguity handling, and error recovery behavior.

## Test/build signals
The module emits detailed build-time metrics: LR(1) state count, silently solved conflicts, remaining reachable states, dumped `.automaton` files, warnings for conflict classes, warnings for never-reduced productions, and logs for extra reductions. These are strong regression signals even without dedicated unit tests.
