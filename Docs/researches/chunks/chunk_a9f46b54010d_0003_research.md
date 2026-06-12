# Chunk Research: chunk_a9f46b54010d_0003

Source path: `sources/gcc/gcc/fold-const.cc`
Line range: 16912-18013

## Scope Notes

This chunk covers the final part of `address_compare`, the complete exported helper `ctor_single_nonzero_element`, and the `#if CHECKING_P` selftest namespace for fold-const behavior through the end of the file.

The range starts mid-function: `address_compare` begins before this chunk at line 16814. The visible portion is the object-size/string-tail-merge and constexpr/integer-comparison decision tail. Lines 17043-18013 are compiled only in checking builds because they are inside `#if CHECKING_P`.

## APIs

- `address_compare(tree_code code, tree type, tree op0, tree op1, tree &base0, tree &base1, poly_int64 &off0, poly_int64 &off1, bool generic)`: only its tail is visible here. It returns `0` for known unequal addresses, `1` for known same bases whose comparison reduces to offset comparison, and `2` for unknown or unsafe cases. This chunk handles object-size checks, one-past/beginning ambiguity, C++ constexpr behavior, string literal tail merging, pointer-versus-integer comparison rules, and final adjacency assumptions.
- `ctor_single_nonzero_element(const_tree t)`: exported by `fold-const.h`. Returns the unique non-zero initializer element in a `CONSTRUCTOR`, or `NULL_TREE` if the input is not a constructor, contains no non-zero element, or contains more than one non-zero element.
- `selftest::assert_binop_folds_to_const(tree lhs, enum tree_code code, tree rhs, tree constant)`: checking-only assertion helper that verifies `fold_build2` returns a specific constant tree pointer.
- `selftest::assert_binop_folds_to_nonlvalue(tree lhs, enum tree_code code, tree rhs, tree wrapped_expr)`: checking-only assertion helper that verifies folding produces a `NON_LVALUE_EXPR` wrapping a given expression.
- `selftest::test_arithmetic_folding()`: checks simple arithmetic identities for addition, subtraction, and multiplication on scalar integer trees.
- `selftest::test_operand_equality::test()`: checks `operand_equal_p` behavior for signed/unsigned casts and arithmetic under `OEP_ASSUME_WRAPV` versus strict equality.
- `selftest::test_fold_vec_perm_cst::*`: a checking-only test namespace for `fold_vec_perm_cst` and its VLA vector-constant mask validation. It defines vector builders, result validators, and targeted test functions for all supported simple VLA integer vector modes and mixed VNx4SI/V4SI cases.
- `selftest::test_vector_folding()`: checks vector equality/inequality folds that return scalar booleans.
- `selftest::test_vec_duplicate_folding()`: verifies `fold_unary(VEC_DUPLICATE_EXPR, ...)` matches a vector constant built from a scalar value.
- `selftest::fold_const_cc_tests()`: checking-only test entry point called from GCC selftest infrastructure. It runs the arithmetic, vector, vector-duplicate, vector-permutation, and operand-equality tests.

## Control Flow

The visible tail of `address_compare` first computes `size0` and `size1` for the two already-discovered bases. `STRING_CST` bases use `TREE_STRING_LENGTH` after validating constant offsets, `FUNCTION_DECL` bases are treated as size 1, and other declarations use `DECL_SIZE_UNIT` only if it fits a `poly_int64`. Invalid or nonrepresentable sizes move `equal` back to the conservative `2` state.

If the bases are known distinct (`equal == 0` from the earlier part of the function), the function detects the ambiguous case where one pointer may refer to the start of one object while the other may refer to one-past-the-end of another. It punts by setting `equal = 2`, then recovers to `0` if the offsets are known equal and either non-zero or both object sizes are known non-zero. This keeps non-adjacent distinct-object comparisons foldable while preserving cases where language rules or object adjacency make equality unspecified.

For C++ constant-expression folding, the function returns immediately when the comparison is unsafe or unknown after the object-boundary analysis. For two string literals, it performs byte comparisons from and before the pointed-to offsets. If suffix and preceding bytes make tail merging possible, it returns `2`; otherwise it returns `0` because the pointers must differ. After string handling, C++ constexpr mode returns `0` for remaining distinct-object cases.

For non-constexpr mode, pointer-typed comparisons are not folded based on adjacent-object assumptions and return `0` only for the known distinct case. Integral comparisons of addresses apply extra assumptions: string literals are not adjacent to variables, and automatic variables are not adjacent to globals. If neither assumption applies, the function returns the current `equal` value.

`ctor_single_nonzero_element` is linear. It rejects non-`CONSTRUCTOR` inputs, iterates `CONSTRUCTOR_ELTS` with `vec_safe_iterate`, ignores elements for which `integer_zerop` or `real_zerop` is true, remembers the first non-zero value, and returns `NULL_TREE` on the second non-zero value.

The selftest block is organized as a dispatcher plus independent suites. Arithmetic and vector scalar-boolean tests construct trees, call the public folding builders, and assert folded results. Operand-equality tests build paired expressions that differ by signedness conversions and verify which comparisons become equal only when wrapping signed overflow is assumed.

The vector permutation tests follow a reusable pattern: build randomized `VECTOR_CST` inputs, construct a `vec_perm_builder` mask, create `vec_perm_indices`, call `fold_vec_perm_cst`, then validate either the folded result elements or a `NULL_TREE` result plus diagnostic `reason`. The top-level `test_fold_vec_perm_cst::test()` walks all integer vector machine modes, filters to supported simple VLA sizes, runs tests gated by the minimum constant coefficient of `GET_MODE_NUNITS`, and separately runs mixed VLA/VLS VNx4SI and V4SI tests if both modes are available.

`fold_const_cc_tests()` is the only non-static symbol in the selftest block. It calls the visible selftest suites in a fixed order; external selftest code calls this function under `CHECKING_P`.

## State Mutations

- `address_compare` mutates its reference outputs indirectly through earlier setup outside this chunk (`base0`, `base1`, `off0`, `off1`) and in this visible tail mutates only local `size0`, `size1`, and `equal` before returning a classification.
- `ctor_single_nonzero_element` has no persistent side effects. It reads constructor vector contents and returns an existing `tree` value pointer.
- The selftests allocate temporary tree nodes and declarations through GCC tree-building APIs such as `create_tmp_var_raw`, `build_int_cst`, `build_vector_type`, `build_vector_type_for_mode`, `tree_vector_builder`, `fold_build1`, `fold_build2`, `fold_convert`, and `build_vector_from_val`.
- `build_vec_cst_rand` consumes the C library pseudo-random generator via `rand()`, so individual generated vector elements vary by test run unless the global selftest harness fixes the seed. The tests are mostly property-shaped, but one PR111648 case explicitly tolerates accidental natural stepped sequences.
- Vector permutation tests instantiate and mutate local `tree_vector_builder` and `vec_perm_builder` objects via `quick_push`; result builders and canonicalization happen inside `fold_vec_perm_cst` in an earlier part of the file.
- Assertions use GCC selftest macros (`ASSERT_TRUE`, `ASSERT_FALSE`, `ASSERT_EQ`, `ASSERT_NE`) and can abort/fail the checking build's selftest run, but they do not change production compiler state.
- `test_fold_vec_perm_cst::test()` observes target state through `targetm.vector_mode_supported_p` and `targetm.vectorize.preferred_simd_mode`; it does not alter target hooks.

## Dependencies

This chunk depends on GCC tree and poly-int primitives used throughout `fold-const.cc`: `tree`, `const_tree`, `tree_code`, `poly_int64`, `poly_uint64`, `HOST_WIDE_INT`, `TREE_CODE`, `TREE_TYPE`, `TREE_OPERAND`, `STRING_CST`, `FUNCTION_DECL`, `CONSTRUCTOR`, `INTEGER_CST`, `VECTOR_CST`, `DECL_SIZE_UNIT`, `TREE_STRING_LENGTH`, `TREE_STRING_POINTER`, `CONSTRUCTOR_ELTS`, `VECTOR_CST_*`, `TYPE_VECTOR_SUBPARTS`, `GET_MODE_*`, and mode iteration macros.

The visible `address_compare` tail depends on earlier work in the same function and earlier chunks: base extraction via `get_addr_base_and_unit_offset`, MEM_REF offset adjustment, symbol-table address equivalence, previous assignment to `equal`, `folding_cxx_constexpr`, `folding_initializer`, and the caller's interpretation of the `0`/`1`/`2` result.

The object-size and equality logic uses helper predicates and conversions including `tree_fits_poly_int64_p`, `tree_to_poly_int64`, `maybe_eq`, `known_eq`, `known_ne`, `INTEGRAL_TYPE_P`, `is_global_var`, `DECL_P`, and the C library `memcmp`.

`ctor_single_nonzero_element` depends on constructor-vector iteration (`vec_safe_iterate`) and zero predicates (`integer_zerop`, `real_zerop`). Its declaration is in `sources/gcc/gcc/fold-const.h`.

The selftests depend on fold/build APIs and global tree nodes defined elsewhere: `fold_build1`, `fold_build2`, `fold_convert`, `fold_unary`, `operand_equal_p`, `build_zero_cst`, `build_one_cst`, `build_int_cst`, `build_index_vector`, `build_vector_type`, `build_vector_type_for_mode`, `build_vector_from_val`, `wide_int_to_tree`, `vector_cst_elt`, `integer_nonzerop`, `integer_type_node`, `unsigned_type_node`, `long_long_integer_type_node`, `boolean_type_node`, `ssizetype`, and `ssize_int`.

The vector-permutation selftests specifically target `fold_vec_perm_cst` and, through its `reason` output, `valid_mask_for_fold_vec_perm_cst_p`, both defined earlier in `fold-const.cc`. They rely on exact reason strings such as `"cannot divide selector element by arg len"`, `"step is not multiple of npatterns"`, `"not a natural stepped sequence"`, and `"crossed input vectors"`.

External selftest linkage is through `sources/gcc/gcc/selftest.h` and `sources/gcc/gcc/selftest-run-tests.cc`, where `fold_const_cc_tests()` is declared and called in checking builds.

## Risks And Edge Cases

- The chunk starts after `address_compare` has already determined bases, offsets, and the initial `equal` state. Any research or edits limited to this chunk cannot fully validate the meaning of `equal == 0/1/2` without the preceding function body.
- `address_compare` deliberately returns conservative `2` for several cases: out-of-bounds string offsets, nonrepresentable declaration sizes, possible start/end adjacency, non-zero function offsets handled just before this chunk, and possible string-literal tail merging. Over-folding any of these could miscompile pointer comparisons or break C++ constexpr diagnostics.
- The string-tail-merge check compares bytes after the pointer and then bytes before the pointer up to the smaller offset. It assumes GCC's string literal merging model; target or front-end changes to string pooling could affect the safety of returning `0` versus `2`.
- In constexpr mode, unsafe pointer comparisons return before the non-constexpr integer-address assumptions. This is intentional because C++ constant evaluation has stricter unspecified-behavior handling than ordinary folding.
- The comment at lines 16955-16957 says "both sizes are no zero"; it appears to mean "non-zero." The code uses `known_ne(size0, 0) && known_ne(size1, 0)`.
- `ctor_single_nonzero_element` treats only integer and real zeros as zero. Other zero-like constant forms, aggregate zeros, complex zeros, or vector zeros are not classified by this helper unless `integer_zerop` or `real_zerop` handles them.
- `ctor_single_nonzero_element` returns `NULL_TREE` both for no non-zero element and for multiple non-zero elements, so callers cannot distinguish those cases from the return value alone.
- The selftests use `rand()` for vector contents. Most tests assert structural properties independent of exact values, but the PR111648 test documents that random inputs can accidentally form a natural stepped sequence and therefore may not always exercise the failure path.
- Several vector tests assert exact diagnostic `reason` strings from `fold_vec_perm_cst` internals. Renaming reason text without updating tests will fail checking builds even if behavior is semantically unchanged.
- `is_simple_vla_size` accepts only non-constant sizes of form `C + Cx` with power-of-two `C` and no higher coefficients. Targets with other VLA encodings are intentionally skipped by these tests, so coverage is partial.
- Mixed VNx4SI/V4SI tests are conditional on discovering both modes and target support. Architectures without those modes will not run that coverage.
- `test_vec_duplicate_folding` uses `targetm.vectorize.preferred_simd_mode`; if the preferred mode is not vector-like, `GET_MODE_NUNITS` may be 1 and the test still expects folding to match `build_vector_from_val`.

## Unresolved Cross-Chunk References

- The start of `address_compare` is outside this chunk. It defines the function contract, SSA unwrapping, base/offset extraction, `MEM_REF` handling, `generic` behavior, symtab address equality, and the initial `equal` classification used at line 16912.
- Callers of `address_compare` in pattern folding and GIMPLE/GENERIC simplification are outside this chunk; they determine whether return values `0`, `1`, and `2` become folded comparisons or punts.
- `fold_vec_perm_cst` and `valid_mask_for_fold_vec_perm_cst_p` are defined earlier around lines 10489-10605. The selftests here describe and enforce their behavior but do not contain the implementation under test.
- The vector constant canonicalization performed by `tree_vector_builder::build` and `fold_vec_perm_cst` is external to this chunk; validators intentionally allow fewer actual encoded elements than expected in VLA results.
- Declarations and broader uses of `ctor_single_nonzero_element` are outside this chunk. Repository search in this checkout shows only its declaration in `fold-const.h` and its definition here, but generated files or downstream branches could call it.
- The selftest harness, seeding policy for `rand()`, assertion behavior, and the call site for `fold_const_cc_tests()` are outside this chunk in GCC's selftest infrastructure.
- Target hook behavior for vector mode discovery/support is outside this file; it controls which vector permutation cases actually execute on a given build target.
