# Research: sources/gcc/gcc/expr.h

## Purpose
`expr.h` declares GCC's expression expansion interface: the APIs that turn tree/GIMPLE-level values, assignments, constructors, block operations, calls, and CRC helpers into RTL. It is a central contract between the middle end, expander, target hooks, and final RTL generation.

## Important APIs/Data Structures
- `enum expand_modifier`: controls how `expand_expr` may materialize values, including normal expansion, stack-parameter expansion, sum-preserving expansion, constant-address memory, write-only targets, and memory-preferred results.
- `struct separate_ops`: carries decomposed unary/binary/ternary tree operations for `expand_expr_real_1` and related helpers.
- Block operation APIs: `emit_block_move`, `emit_block_move_hints`, `emit_block_cmp_hints`, `clear_storage`, `set_storage_via_libcall`, `set_storage_via_setmem`, `store_by_pieces`, `clear_by_pieces`.
- Register grouping APIs: `move_block_to_reg`, `move_block_from_reg`, `gen_group_rtx`, `emit_group_load`, `emit_group_move`, `emit_group_store`.
- Expression APIs: `expand_assignment`, `store_expr`, `force_operand`, `expand_expr_real`, `expand_expr_real_1`, `expand_expr_real_2`, `expand_expr_real_gassign`, `expand_expr`, `expand_normal`.
- Constructor and padding helpers: `ctor_completeness`, `categorize_ctor_elements`, `type_has_padding_at_level_p`, `store_constructor`.

## Control Flow
This header does not implement control flow; it defines the callable surface used during RTL expansion. Typical callers initialize target/function expression state through `init_expr_target` and `init_expr`, lower tree expressions via `expand_expr` or `expand_normal`, force complex address/arithmetic RTL through `force_operand`, and then emit moves, stores, constructor data, or block operations through the declared helpers.

## Dependencies
- Relies on GCC core types such as `tree`, `rtx`, `rtx_insn`, `machine_mode`, `fixed_size_mode`, `poly_int64`, `profile_probability`, and `gassign`.
- Uses built-in function identifiers for libcall-backed block operations.
- Depends on target mode, optab, alignment, and memory-operation conventions supplied elsewhere in GCC.

## Integration Points
- Included by RTL expanders and optimization passes that need to generate or rewrite RTL, including extension DCE via `emit_move_insn`.
- The inline `emit_block_*_via_libcall` wrappers bind high-level block operations to `BUILT_IN_MEMCPY`, `BUILT_IN_MEMMOVE`, and `BUILT_IN_MEMCMP`.
- `expand_expr` and `expand_normal` are public convenience entry points for code that does not need the full `expand_expr_real` parameter set.
- Constructor and padding declarations connect tree initializer analysis to actual RTL stores.

## Risks
- `expand_modifier` values are semantic contracts; misuse can create illegal addresses, overly materialized constants, or incorrect write-only/memory-only handling.
- Block-operation hint APIs carry many alignment and size parameters, so argument ordering and units are easy to confuse.
- Register group APIs assume ABI-specific non-consecutive register layouts represented as RTL `PARALLEL`s.
- Constructor completeness and padding decisions can affect correctness for zero-initialization and information disclosure.

## Test/Build Signals
- Compile-time signals include successful type checking across files that include `expr.h` and link resolution for all declared expansion helpers.
- Runtime/build validation comes indirectly from RTL expansion tests, ABI call/return tests, constructor initialization tests, and target block-move/libcall tests.
- CRC helper declarations should be exercised by tests that enable table-based and reversed CRC expansion.
