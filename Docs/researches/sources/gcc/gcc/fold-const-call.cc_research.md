# Research: sources/gcc/gcc/fold-const-call.cc

## Purpose
This file folds calls to built-in and internal functions when their arguments are compile-time constants. It covers scalar and complex math functions, integer bit operations, string and memory builtins, vector reductions and conversions, selected internal functions, saturating arithmetic, overflow-checking arithmetic, and fused multiply-add variants.

## Important APIs/Data Structures
- Public entry points are the three overloads of `fold_const_call` for one, two, and three arguments, plus `build_cmp_result`.
- Constant predicates `integer_cst_p`, `real_cst_p`, `complex_cst_p`, and `size_t_cst_p` gate folding to safe constant inputs.
- MPFR/MPC helper layers include `do_mpfr_ckconv`, `do_mpfr_arg1`, `do_mpfr_sincos`, `do_mpfr_arg2`, `do_mpfr_arg3`, `do_mpc_ckconv`, `do_mpc_arg1`, and `do_mpc_arg2`.
- Numeric folding dispatchers use naming by argument/result shape: `fold_const_call_ss`, `fold_const_call_cs`, `fold_const_call_sc`, `fold_const_call_cc`, `fold_const_call_sss`, `fold_const_call_ccc`, and `fold_const_call_ssss`.
- Specialized helpers handle `logb`, `significand`, conversions to integers, `pow`, `nextafter`, exponent loading, NaN construction, vector reductions, vector conversion, `WHILE_ULT`, fold-left, vector insert/extract, and scalar integer saturating add.
- Core GCC data structures include `tree`, `combined_fn`, `REAL_VALUE_TYPE`/`real_value`, `real_format`, `wide_int`, `wide_int_ref`, vector constants, and `tree_vector_builder`.

## Control Flow
Each public `fold_const_call` overload first handles arity-specific nonnumeric builtins, then falls back to `fold_const_call_1` for numerical folding. The one-argument overload handles `strlen`, NaN constructors, vector reductions, and vector conversion before numerical dispatch. The two-argument overload handles string search/compare builtins, fold-left vector operations, `SAT_ADD`, and overflow-checking add/sub/mul before numerical dispatch. The three-argument overload handles bounded string/memory builtins, `WHILE_ULT`, and carry-returning unsigned add/subtract before numerical dispatch.

Numerical dispatch inspects argument tree codes and modes. Integer constants are folded through `wide_int` helpers. Real constants are folded using GCC real helpers or MPFR, then rebuilt as `REAL_CST`, integer trees, or complex trees depending on the result type. Complex constants are folded through MPC helpers for complex-to-complex operations or MPFR `hypot` for complex absolute value. Three-real-argument operations primarily fold FMA-family calls.

The MPFR/MPC paths clear floating-point library flags, compute at target precision, and only accept results that are finite, not underflowed or overflowed, exactly representable in GCC's `REAL_VALUE_TYPE`, and compatible with flags such as `-frounding-math`, `-ftrapping-math`, `-ferrno-math`, and signaling-NaN handling.

## Dependencies
- Includes `realmpfr.h`, `tree.h`, `stor-layout.h`, `options.h`, `fold-const.h`, `fold-const-call.h`, `case-cfn-macros.h`, `tm.h`, `builtins.h`, `gimple-expr.h`, and `tree-vector-builder.h`.
- Depends on MPFR and MPC APIs for transcendental and complex arithmetic.
- Uses target macros `CLZ_DEFINED_VALUE_AT_ZERO` and `CTZ_DEFINED_VALUE_AT_ZERO`.
- Relies on option globals such as `flag_rounding_math`, `flag_errno_math`, `flag_trapping_math`, `flag_signaling_nans`, and `flag_unsafe_math_optimizations`.
- Uses tree construction and folding utilities such as `build_int_cst`, `wide_int_to_tree`, `build_real`, `build_complex`, `const_binop`, `fold_unary`, `fold_convert`, and pointer-plus folding.

## Integration Points
- Declared by `fold-const-call.h` and called by GCC constant folding paths that recognize `combined_fn` calls.
- Integrates with builtin recognition through `combined_fn` cases and `CASE_CFN_*` macros.
- Feeds tree simplification by returning constant `tree` nodes or `NULL_TREE` when folding is unsafe.
- Shares string and byte constant extraction helpers with builtin folding through `c_getstr`, `getbyterep`, and `target_char_cst_p`.
- Vector folding connects internal vector functions to `VECTOR_CST` construction and `tree_vector_builder`.

## Risks
- Incorrectly folding when math flags require exceptions, errno, exact rounding, or signaling-NaN side effects would change observable program behavior.
- MPFR/MPC folding is limited to binary floating formats for many paths; decimal or unusual target formats must fall back safely.
- Integer bit operations at zero depend on target-defined behavior for CLZ/CTZ, so defaulting must match target contracts.
- String and memory builtins must avoid dropping side effects; zero-length cases explicitly check side effects before returning constants.
- Overflow-checking and carry-returning internal functions must preserve overflow indicators, not just arithmetic results.
- Vector folding currently handles only constant vectors and, for extract/shift-insert, mostly uniform vectors; assuming more general vector behavior would be unsafe.

## Test/Build Signals
- Build signals include availability and version compatibility of MPFR/MPC and target macros used by bit-operation folding.
- Math folding tests should cover normal, boundary, NaN, infinity, zero, errno/trapping, rounding-math, and signaling-NaN cases.
- Builtin string and memory tests should check both successful folds and side-effect-preserving nonfolds.
- Integer tests should cover bit operations at zero, byte swap, bit reverse, saturating add, overflow-returning arithmetic, and carry-returning add/subtract.
- Vector tests should cover reductions, conversions, `WHILE_ULT`, uniform vector extract, and fold-left behavior.
