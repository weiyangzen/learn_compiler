# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/lr1.mli

## Purpose
`lr1.mli` publishes the merged LR(1) automaton API that the rest of Menhir uses after Pager-style construction.

## Important APIs/data structures
It exposes abstract `node`, ordered/map/set modules over nodes, entry-state lookup, numbering, access to the backing `Lr0.lr1state`, structural queries such as `incoming_symbol`, `predecessors`, `transitions`, `reductions`, `forbid_default_reduction`, conflict and traversal helpers, and post-processing functions `default_conflict_resolution`, `extra_reductions`, and `production_where`.

## Control flow
The comments define the lifecycle clearly: build merged states, inspect conflicts, run conflict resolution, optionally add extra reductions, then query production reduction locations. Traversal APIs (`fold`, `iter`, `targets`, `conflicts`, `reverse_dfs`) support later analyses over the finished graph.

## Dependencies
The signature depends on `Grammar`, `Lr0`, `Item`, `Stretch`, set/map modules, and terminal/production mappings.

## Integration points
This is the contract used by backends, conflict reporters, inspection utilities, and the partial canonical reconstruction in `lr1partial.ml`. The `fold_entry` helper makes start-state metadata available without clients re-deriving it.

## Risks
Several APIs are order-sensitive or phase-sensitive, especially `production_where`, whose comment says it is invalid before default conflict resolution. The abstract type hides representation but not mutability and sequencing assumptions.

## Test/build signals
The comments around silent resolution, ambiguity handling, and `production_where` timing are explicit validation cues. Downstream build stability depends on these contracts remaining unchanged.
