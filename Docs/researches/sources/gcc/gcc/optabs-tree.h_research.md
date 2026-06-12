# Research: sources/gcc/gcc/optabs-tree.h

## Purpose
Declares tree-oriented optab query helpers that let middle-end tree passes reason about target support without dropping into RTL details.

## Important APIs/data structures
- `enum optab_subtype`: distinguishes scalar vs vector shift/rotate forms and mixed-sign dot-product handling.
- `optab_for_tree_code`.
- Support predicates: `supportable_half_widening_operation`, `supportable_convert_operation`, `expand_vec_cmp_expr_p`, `expand_vec_cond_expr_p`, `target_supports_op_p`, `target_supports_mask_load_store_p`, `can_vec_mask_load_store_p`.
- `init_tree_optimization_optabs` and `get_len_load_store_mode`.

## Control flow
The header contains declarations only. Callers use it to map tree expressions to optabs or to ask whether the current target supports specific vector/tree operations and memory-operation flavors.

## Dependencies
- Includes `optabs-query.h`, so it inherits the lower-level optab query vocabulary.
- Depends on tree and internal-function types in its function signatures.

## Integration points
Acts as the public API boundary for `optabs-tree.cc`. Tree optimizers and vectorization passes can include this header to make legality decisions and choose internal functions for masked or length-qualified operations.

## Risks
- The `optab_subtype` contract is subtle; callers must choose the right subtype or they can query the wrong optab family.
- Because the API mixes legality checks with mode-discovery helpers, misuse can lead to optimistic code paths in callers.

## Test/build signals
Compile-time integration across tree optimizers is the immediate signal. Runtime correctness is covered indirectly by vectorizer and expansion tests that use the declared helpers.
