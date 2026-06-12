# Research: sources/gcc/gcc/optabs-tree.cc

## Purpose
Bridges tree-level operations and target optabs. It maps `tree_code`s to optabs, checks whether vector conversions and widening operations are supportable, snapshots target optab state into optimization nodes, and answers tree-oriented support questions for vector comparisons and masked/length-qualified memory operations.

## Important APIs/data structures
- `optab_for_tree_code`: large mapping from `tree_code` plus type/subtype to the right optab.
- `supportable_half_widening_operation` and `supportable_convert_operation`.
- Vector compare/cond helpers: `expand_vec_cmp_expr_p`, `expand_vec_cond_expr_p`.
- Optimization-state setup: `init_tree_optimization_optabs`.
- Capability helpers: `target_supports_op_p`, `target_supports_mask_load_store_p`, `can_vec_mask_load_store_p`, `get_len_load_store_mode`.
- Uses `TREE_OPTIMIZATION_BASE_OPTABS` / `TREE_OPTIMIZATION_OPTABS` for per-optimization-node target snapshots.

## Control flow
`optab_for_tree_code` first handles direct opcode families such as shifts, widening ops, dot products, packs/unpacks, and vector-specific forms, then falls back to trapv/saturating arithmetic mapping. Higher-level queries use that mapping plus `optabs-query` helpers:
- widening/convert support checks verify mode relationships and required conversion or arithmetic handlers;
- vector compare support asks for comparison or equality-specific icodes;
- masked and len load/store support probes either direct vector mode support or searches preferred/alternate vector modes for scalar types;
- `init_tree_optimization_optabs` rebuilds optab state only when the current target differs from the node's recorded base state.

## Dependencies
- Tree/type system, target hooks, optab queries, mode/layout helpers, and internal functions.

## Integration points
This file is used by vectorization and generic tree expansion to decide whether a tree operation can be lowered efficiently on the current target. It is the tree-facing counterpart to `optabs-query.cc`.

## Risks
- The mapping table is long and policy-heavy; omissions or wrong signedness decisions directly change optimization legality.
- Comments note some scalar-only adjustment logic for div/mod that vector paths do not emulate; unsupported vector cases intentionally return `unknown_optab`.
- Snapshotting target optabs into optimization nodes relies on structural equality of `target_optabs`.

## Test/build signals
No local selftests. Coverage comes from vectorizer, gimple expansion, and target-specific codegen tests, plus successful bootstrap on targets with diverse vector/mask features.
