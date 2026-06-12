# Research: sources/gcc/gcc/value-query.cc

## Purpose
`value-query.cc` provides the default implementation of GCC's `range_query` abstraction. It converts the abstract query interface from [`value-query.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-query.h) into concrete behavior for constants, SSA names, expressions, CFG contexts, and globally stored SSA range metadata.

## Important APIs/Data Structures
- `range_query::value_of_expr/value_on_edge/value_of_stmt/value_on_entry/value_on_exit`: singleton-valued wrappers that ask range questions and return a `tree` constant only when the resulting `vrange` is a singleton.
- `range_query::range_on_edge/range_on_entry/range_on_exit/range_of_stmt`: default routing helpers that forward back to `range_of_expr` unless a derived query overrides them.
- `range_query::get_tree_range`: the central dispatcher for folding constants, SSA names, unary/binary/comparison trees, `ADDR_EXPR`, and `POLY_INT_CST` into a `vrange`.
- `range_query::invoke_range_of_expr`: selects the correct context-specific query entry point from statement, basic-block entry/exit, or edge context.
- `gimple_range_global`: reads global SSA metadata from `SSA_NAME_RANGE_INFO` or pointer non-null state from `SSA_NAME_PTR_INFO`.
- `global_range_query global_ranges`: the process-wide fallback implementation used when a function has no active specialized range query.
- Oracle members `m_relation`, `m_infer`, `m_gori`, and `m_map`: lazily attached analysis helpers for relations, inferred ranges, and GORI edge reasoning.

## Control Flow
- Basic query methods first reject unsupported types with `value_range::supports_type_p`, then allocate a temporary `value_range`, call the matching range query, and only return a `tree` if the range is singleton.
- `value_of_expr` and `value_on_edge` have an extra fallback for unreachable code: if the contextual range comes back `UNDEFINED`, they re-query globally to recover literal constants.
- `get_tree_range` is the main expression evaluator:
  - `TYPE_P(expr)` becomes `VARYING` for that type.
  - integer constants, real constants, and some address constants become exact singleton or nonzero ranges.
  - SSA names use `invoke_range_of_expr` for normal range-aware names and `gimple_range_global` for abnormal or virtual names.
  - binary, comparison, and unary trees recursively query operand ranges and use `range_op_handler::fold_range`; unsupported operations degrade to `VARYING`.
  - anything else defaults to `VARYING` after type validation.
- Oracle lifecycle is explicit: `create_*` allocates lazily, `destroy_*` tears them down, and `share_query` lets one query instance borrow another's oracle state without owning destruction.
- `global_range_query::range_of_expr` is intentionally thin: non-SSA trees go through `get_tree_range`, SSA names go straight to `gimple_range_global`.

## Dependencies
- Core GCC IL and tree machinery from `tree.h`, `gimple.h`, `ssa.h`, and `fold-const.h`.
- Range ecosystem types from `gimple-range.h`, `value-query.h`, and `value-range-storage.h`.
- Dominator-sensitive relation logic through `relation_oracle`, inference through `infer_range_oracle`, and outgoing-edge reasoning through GORI classes.
- Global metadata readers `SSA_NAME_RANGE_INFO`, `SSA_NAME_PTR_INFO`, and helper predicates such as `gimple_range_ssa_p`, `nonnull_arg_p`, and `tree_single_nonzero_warnv_p`.

## Integration Points
- Optimization passes subclass `range_query` and override at least `range_of_expr`; more precise passes can also override statement, edge, entry, or exit queries.
- `gimple_range_global` bridges this file to the global SSA range caches populated elsewhere in GCC.
- `get_tree_range` depends on `range_op_handler` so query consumers automatically benefit from range-folding logic implemented in the wider range framework.
- Oracle creation hooks allow the same query object to expose dominance relations, inferred ranges, and GORI information to consumers without changing the query API.

## Risks
- Precision is intentionally lossy for unsupported operators or types because the fallback is usually `VARYING`.
- The singleton wrappers can hide contextual information: callers that need non-singleton precision must use the `range_*` APIs instead of `value_*`.
- `share_query` is ownership-sensitive; misuse would create double-free or dangling-oracle bugs, so the `m_shared_copy_p` convention is critical.
- Pointer handling is conservative and depends on `SSA_NAME_PTR_INFO` plus historical non-null propagation rules documented in comments.
- Global fallback on `UNDEFINED` in unreachable code can recover constants, but it also means callers must distinguish "no contextual fact" from "globally known constant".

## Test/Build Signals
- This file has no local `selftest` block.
- Build-time checking relies on many `gcc_checking_assert` calls for CFG-context exclusivity, SSA shape, and oracle lifecycle invariants.
- Functional confidence comes mainly from integration with the broader ranger framework and the selftests in [`value-range.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.cc), which exercise the range objects this query layer produces and consumes.
