# Research: sources/gcc/gcc/gimple.h

## Purpose

`gimple.h` is the central public definition header for GCC's GIMPLE intermediate representation. It defines the statement code taxonomy, the in-memory tuple layouts for each major statement family, checked casting and classification helpers, operand accessors, builder APIs, and sequence manipulation entry points used by the middle end. The file acts as the contract between optimization/transformation passes and the underlying IR representation.

## Important APIs/data structures

- `enum gimple_code` enumerates all statement kinds via `gimple.def`, with `gimple_code_name[]` providing printable names.
- `enum gimple_rhs_class` and `gimple_rhs_class_table[]` classify which tree expression forms are valid on assignment right-hand sides.
- `enum gf_mask`, `enum gimple_debug_subcode`, and `enum plf_mask` define compact flag spaces stored in `gimple.subcode` or pass-local flag bits.
- `struct gimple` is the base tuple. Its core fields include `code`, status bits such as `modified` and `has_volatile_ops`, `subcode`, `uid`, `num_ops`, `location`, `bb`, and the `next`/`prev` links that make a statement also serve as a sequence node.
- Derived layouts separate statement families by operand/storage needs: `gimple_statement_with_ops_base`, `gimple_statement_with_ops`, `gimple_statement_with_memory_ops_base`, `gimple_statement_with_memory_ops`, and specialized nodes such as `gcall`, `gbind`, `gphi`, `gtry`, `gasm`, and multiple OpenMP-specific records.
- `enum gimple_statement_structure_enum` plus `gss_for_code_[]` map a `gimple_code` to the physical storage class used for allocation and operand offset lookup.
- Type-safe downcast support is exposed through `GIMPLE_CHECK`, `GIMPLE_CHECK2`, and many `is_a_helper<>` specializations. These let callers use `dyn_cast`/`as_a` patterns while optionally trapping on mismatched codes under `ENABLE_GIMPLE_CHECKING`.
- Construction APIs include `gimple_alloc`, `gimple_init`, and a large builder family such as `gimple_build_assign`, `gimple_build_call`, `gimple_build_cond`, `gimple_build_switch`, `gimple_build_bind`, exception builders, debug builders, and many OpenMP builders.
- Generic operand and shape APIs include `gimple_num_ops`, `gimple_op`, `gimple_set_op`, `gimple_get_lhs`, `gimple_set_lhs`, assignment-specific accessors like `gimple_assign_rhs1_ptr`, and call-specific accessors like `gimple_call_arg`, `gimple_call_set_lhs`, `gimple_call_internal_fn`, and `gimple_call_num_args`.
- Sequence utilities expose `gimple_seq_add_stmt`, `gimple_seq_add_seq`, `gimple_seq_copy`, `gimple_seq_discard`, `gimple_seq_first`, `gimple_seq_last`, `gimple_seq_empty_p`, and related helpers for basic-block sequence ownership.

## Control flow

This header mostly defines data and inline access paths rather than runtime control flow, but its abstractions shape how control moves through the middle end:

- Callers identify statement kind with `gimple_code` or category predicates such as `is_gimple_assign` and `is_gimple_call`.
- The code-to-structure mapping in `gss_for_code_[]` determines which tuple layout is legal and where operand vectors reside.
- Accessors such as `gimple_op` and `gimple_assign_rhs1` read and mutate operands through layout-aware offsets instead of direct field peeking.
- Builders create properly initialized tuples so later passes can traverse or rewrite them uniformly.
- Sequence helpers thread statements into doubly-linked `gimple_seq` lists, which downstream iterators and CFG code consume.
- Checking helpers optionally enforce the expected statement class at the point of access, turning structural misuse into immediate assertion failures.

## Dependencies

- Includes: `tree-ssa-alias.h`, `gimple-expr.h`, `bitmap.h`, `value-range.h`, and `value-query.h`.
- The header depends heavily on GCC core types that are visible through prior includes in translation units: `tree`, `basic_block`, `location_t`, `va_list`, `vec<>`, `internal_fn`, `combined_fn`, and `function`.
- Generated definition files `gimple.def` and `gsstruct.def` drive statement code and structure enumeration.
- Many declarations are intentionally cross-module hooks whose implementations live elsewhere, such as allocation/building logic, alias analysis helpers, warning suppression, and statement property queries.

## Integration points

- Middle-end passes include this header to inspect, build, clone, and mutate GIMPLE statements.
- SSA and alias-aware passes integrate through fields like `use_ops`, `vdef`, `vuse`, `call_used`, and `call_clobbered`.
- CFG and iterator machinery integrate through `bb`, linked-list sequence nodes, and helpers like `set_bb_seq`.
- Tree-to-GIMPLE lowering and post-lowering cleanup use builder/accessor APIs from this header as the normalized way to materialize legal statements.
- OpenMP lowering, EH lowering, debug info preservation, and transaction support all depend on the specialized tuple classes declared here.

## Risks

- The file encodes strict layout invariants. Several structures require operand arrays to be the last field, and incorrect extension would silently corrupt memory layout assumptions.
- `subcode` multiplexes multiple flag domains. Misinterpreting the active meaning for a statement kind can produce invalid semantics without changing the outer `gimple_code`.
- Many predicates and accessors are non-recursive or assume the caller already knows the tuple class. In non-checking builds, misuse can degrade into unsafe casts rather than loud failures.
- Sequence linkage is embedded in the statement itself. Incorrect manual list manipulation can break traversal, block ownership, or later updates.
- The interface surface is broad and shared across many passes, so behavioral changes in accessors or builders can have wide blast radius.

## Test/build signals

- `ENABLE_GIMPLE_CHECKING` is the main built-in validation signal in this header. It turns `GIMPLE_CHECK`/`GIMPLE_CHECK2` into structural assertions and routes failures to `gimple_check_failed`.
- The existence of rich builder and accessor APIs suggests the intended correctness strategy is to centralize tuple creation and mutation through these helpers rather than direct field writes.
- `dump_gimple_statistics`, warning-copy helpers, and call/assignment property queries indicate this header supports both debugging and invariant-preserving transformations, but it does not itself define standalone tests or build recipes.
