# Research: sources/gcc/gcc/gimple-range-fold.cc

## Purpose
This file implements GCC's statement range folder. It turns GIMPLE statements into `vrange` results, supports inverse reasoning for operands, records discovered relations, handles special cases such as readonly loads and loop PHIs, and bridges the generic range-op tables with CFG-aware operand lookup.

## Important APIs/Data Structures
The file implements the `fur_source` hierarchy declared in the header. `fur_source` defaults to querying the active `range_query`, `fur_stmt` adds statement context and relation queries, `fur_edge` resolves operands on an edge, `fur_depend` records relations and informs `ranger_cache` when dependencies change, and the internal `fur_list` feeds explicit operand vectors into folds.

Free APIs implemented here include the `fold_range` overloads, `op1_range`, `op2_range`, and `fold_relations`. `fur_relation` is a local helper that converts relation callbacks into a `relation_trio`.

The central implementation class is `fold_using_range`. Its key methods are `fold_stmt`, `range_of_range_op`, `range_of_address`, `range_from_readonly_var`, `range_of_phi`, `range_of_call`, `range_of_cond_expr`, `condexpr_adjust`, `range_of_ssa_name_with_loop_info`, `relation_fold_and_or`, and `register_outgoing_edges`.

## Control Flow
`fold_stmt` is the dispatcher. It first handles readonly-load folding, then chooses among address folding, range-op folding, PHI folding, call folding, and `COND_EXPR` folding. If none apply but the LHS is a supported SSA name, it falls back to `gimple_range_global`.

`range_of_range_op` is the standard path for assignments and conditions backed by a `gimple_range_op_handler`. It queries operands through `fur_source`, optionally consults a relation between operands, folds through the generic range operator, records dependencies for GORI, and can emit new relations between LHS and operands or between branch edges and compared SSA names.

Several specialized subflows provide precision that generic range operators do not. `gimple_range_adjustment` recognizes pointer subtraction from `memchr`, `REALPART_EXPR`, and `IMAGPART_EXPR`. `range_of_address` models `ADDR_EXPR` and `MEM_REF` non-null behavior. `range_from_readonly_var` recursively interprets readonly aggregate constructors and unions reachable constant values. `range_of_phi` unions executable incoming ranges, recognizes equivalence-only PHIs, and optionally intersects with loop-derived SCEV information. `range_of_cond_expr` unions or selects the operand ranges and can refine them via `condexpr_adjust` if the condition depends on the chosen value.

`relation_fold_and_or` is a notable optimization path: it reasons about pairs of boolean comparisons feeding `&&` or `||` and can collapse the result to constant true or false when the operand relations make one outcome impossible.

## Dependencies
This file pulls together many GCC subsystems: generic range operators, CFG/loop/SCEV support, IPA return-value range summaries, target and language hooks, and relation/GORI/range-query infrastructure. It directly uses helpers such as `ipa_return_value_range`, `range_of_var_in_loop`, `ctor_for_folding`, and multiple internal-function families.

## Integration Points
The implementation is the computational engine for:

- `ranger_cache` recomputation of SSA definitions.
- GORI backward operand solving through `op1_range` and `op2_range`.
- Relation-oracle updates on statements and edges.
- Inference support when folds expose new non-null or comparison relations.

Because `fur_source` abstracts context, the same file is used in global folds, statement-local folds, and edge-local recomputation.

## Risks
The file contains many precision-sensitive escape hatches. SCEV is disabled when query objects do not match the global query to avoid recursive mismatches. Readonly-load folding is bounded by `param_vrp_cstload_limit`. Some floating and pointer special cases are conservative because exact modeling would require more context or symbolic reasoning.

There is also nontrivial relation complexity. Incorrect registration of relations on edges or PHIs could poison later folds, which is why the code carefully checks equivalence dominance and singleton conditions. Logical relation folding deliberately avoids NaN-sensitive floating comparisons and only handles fully symbolic boolean cases.

## Test/Build Signals
The file uses many `dump_file` detail paths, `gcc_checking_assert` guards, and references to known PRs, which suggests active regression-driven maintenance. It depends on loop, IPA, and constructor-folding infrastructure, so build breakage here would affect a broad slice of GCC optimization passes. No local tests are embedded; the expected validation channel is the GCC testsuite covering VRP, ranger, loop optimizations, and call folding.
