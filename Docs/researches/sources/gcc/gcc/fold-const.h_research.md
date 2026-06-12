# Research: sources/gcc/gcc/fold-const.h

## Purpose
This header is the shared declaration surface for GCC tree constant folding and related expression utilities. It exposes top-level fold entry points, folded builders, native constant encoding/decoding helpers, range and comparison helpers, pointer-offset builders, and the `operand_compare` customization point used for equality and hashing of tree operands.

## Important APIs/Data Structures
- Global folding mode flags: `folding_initializer` and `folding_cxx_constexpr` distinguish initializer folding and manifestly constant-evaluated C++ contexts.
- Native representation APIs: `native_encode_expr`, `native_encode_initializer`, `native_encode_wide_int`, `native_encode_real`, `native_interpret_expr`, `native_interpret_real`, `native_interpret_aggregate`, and `can_native_interpret_type_p`.
- Core folding APIs: `fold`, `fold_init`, `fold_unary_loc`, `fold_binary_loc`, `fold_ternary_loc`, and their `UNKNOWN_LOCATION` macros.
- Folded constructors: `fold_build1_loc`, `fold_build2_loc`, `fold_build3_loc`, `fold_build_call_array_loc`, and initializer-specific variants.
- Tree value reasoning helpers: `operand_equal_p`, `multiple_of_p`, `tree_expr_nonzero_p`, nonnegative and finite/NaN/infinity predicate families, `make_range`, `merge_ranges`, and `simple_condition_p`.
- Constant arithmetic helpers: `wide_int_binop`, `poly_int_binop`, `int_const_binop`, `int_const_convert`, `const_unop`, `const_binop`, and `vector_const_binop`.
- Address and memory helpers: `build_fold_addr_expr_loc`, `fold_indirect_ref_loc`, `build_simple_mem_ref_loc`, `mem_ref_offset`, `build_invariant_address`, `convert_to_ptrofftype_loc`, `fold_build_pointer_plus_loc`, and `fold_build_pointer_plus_hwi_loc`.
- `class operand_compare` provides virtual `operand_equal_p` and `hash_operand` methods plus private/protected helpers for hash/equality consistency.

## Control Flow
There is no executable control flow in this header, but the API shape encodes common call flow. Callers usually build a tree with `fold_build*` or call `fold_*_loc` on an existing operator, which delegates to implementation files to simplify only the top-level expression unless a builder recursively constructs folded operands. Constant-memory clients first encode tree constants with native encoders or decode bytes with native interpreters. Predicate users ask tree property questions, often threading warning-state output through `bool *` parameters. Pointer clients normalize offsets through `convert_to_ptrofftype_loc` and then create folded `POINTER_PLUS_EXPR` nodes.

## Dependencies
- GCC tree infrastructure types such as `tree`, `const_tree`, `tree_code`, `location_t`, `combined_fn`, `gimple`, and `poly_int`/`wide_int` families.
- Real and scalar mode support through `REAL_VALUE_TYPE` and `scalar_float_mode`.
- Memory/stat macros such as `MEM_STAT_INFO`, `CXX_MEM_STAT_INFO`, and location defaults through `UNKNOWN_LOCATION`.
- Optional vector permutation support is guarded by `GCC_VEC_PERN_INDICES_H` and `vec_perm_indices`.
- Some declarations are explicitly implemented outside fold-const proper, including `clear_type_padding_in_mask`, `clear_padding_type_may_have_padding_p`, `arith_overflowed_p`, and `fold_truth_andor_for_ifcombine` in `gimple-fold.cc`.

## Integration Points
- Front ends and middle-end passes include this header to fold constants, build folded tree nodes, reason about ranges, and compare tree operands.
- The native encode/interpret APIs integrate folding with target-memory layout and initializer handling.
- GIMPLE folding and if-combine code use the declarations shared here for padding cleanup and truth-expression folding.
- Pointer arithmetic helpers are the common integration point for passes that need canonical folded address expressions.

## Risks
- The macros hide implicit `UNKNOWN_LOCATION` and allocation-stat arguments, so changing declarations or macro wrappers can break many call sites.
- The two global folding-context flags affect semantic choices, especially C++ constant evaluation; using them for general folding can change language-visible behavior.
- Predicate functions that accept warning-state pointers may be used in diagnostics-sensitive paths, so callers must preserve the distinction between proven properties and warning-producing assumptions.
- Native encode/decode helpers depend on target layout; misuse can silently create target/host representation mismatches.
- `operand_compare` requires equality and hashing to stay consistent, and violations can corrupt hash-based value caches.

## Test/Build Signals
- Build signal: broad GCC compilation is the main header compatibility check because this file is included by many front-end and middle-end translation units.
- Tree folding tests should cover constant arithmetic, pointer-plus folding, comparisons, ranges, strings/vectors, and initializer-specific behavior.
- Diagnostics-sensitive tests should exercise overflow deferral, strict-overflow warnings, under initializer folding, and C++ constexpr folding contexts.
- Target-layout tests should verify native encoding/interpretation for integers, reals, aggregates, padding, and bit-field representation.
