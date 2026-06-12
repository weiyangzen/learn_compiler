# Research: sources/gcc/gcc/gimple-range-fold.h

## Purpose
This header is the front door for statement-level range folding in GCC's ranger subsystem. It declares the APIs that fold GIMPLE statements into result ranges, calculate inverse operand ranges, expose relation discovery, and abstract operand sourcing so the same fold logic can run against globals, statement-local contexts, or edge contexts.

## Important APIs/Data Structures
The primary public functions are the `fold_range` overloads. They support folding with a `range_query`, with an explicit edge context, or with manually supplied operand ranges. `op1_range` and `op2_range` invert statements to derive operand ranges from an assumed LHS range. `fold_relations` extracts a `relation_trio` for a statement.

Two utility predicates are foundational. `gimple_range_type` determines whether a statement has a range-supported result type, and `gimple_range_ssa_p` filters SSA names to those suitable for ranger reasoning.

The header's most important abstractions are the `fur_source` hierarchy and `fold_using_range`. `fur_source` defines how operands and relations are retrieved and registered. `fur_stmt`, `fur_depend`, and `fur_edge` specialize that policy for statement-local queries, dependency-aware ranger queries, and edge-local queries respectively. `fold_using_range` contains the actual folding entry points and specialized helpers for calls, PHIs, addresses, conditional expressions, readonly loads, and relation-aware logical cases.

## Control Flow
Callers typically invoke one of the free `fold_range` functions, which internally constructs a `fold_using_range` plus the appropriate `fur_source`. That setup lets the same fold engine ask for operand ranges without knowing whether they came from the current statement, an edge, or a supplied operand vector.

The relation APIs fit into the same flow. `fur_source` can query or register relations, and `fold_using_range` can use those callbacks to refine folds or emit new relation facts discovered during folding.

## Dependencies
The header depends on the ranger core abstractions defined elsewhere: `range_query`, `gori_map`, `gimple_outgoing_range`, `vrange`, `relation_trio`, `relation_kind`, and GCC `tree`/`gimple` types. It also assumes the existence of relation and GORI infrastructure, though it does not implement them here.

## Integration Points
This API is used by the cache layer for recomputation, by GORI for backward solving, and by callers that need precise per-statement range evaluation without owning the whole ranger engine. The `fur_depend` variant is especially important because it feeds discovered dependencies and relations back into `ranger_cache`.

## Risks
The header makes operand sourcing highly flexible, but that flexibility means correctness depends on using the right `fur_source` variant. Folding a statement with a plain global query when edge context matters will silently return weaker answers. Another subtlety is that `gimple_range_ssa_p` rejects virtual operands and abnormal PHI users, so clients must not assume every SSA name can be reasoned about.

## Test/Build Signals
This file is the shared API boundary for range folding, so changes here affect cache code, GORI, and any pass invoking ranger folds. The presence of targeted helpers for relations, readonly loads, and loop-aware PHI folding indicates that coverage likely comes from GCC optimization regressions rather than from dedicated unit tests.
