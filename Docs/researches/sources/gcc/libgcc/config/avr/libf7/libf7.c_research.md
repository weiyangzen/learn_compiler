# Research: sources/gcc/libgcc/config/avr/libf7/libf7.c

## Purpose
This is the main C implementation file for LIBF7, an AVR-oriented software floating-point library built around the custom `f7_t` format. It implements conversion routines, comparisons, core arithmetic, transcendental functions, constant modules, Horner evaluation, and optional debugging/pretty-print helpers, with each logical function compiled as a separate object under `F7MOD_*` guards.

## Important APIs/Data Structures
- Aliasing/ABI macros: `ALIAS`, `DALIAS`, `LALIAS`.
- Validation and helpers: `f7_assert`, `abs_ssat16`, `add_ssat16`, `sub_ssat16`, `ssat8_range`.
- Conversion modules: `f7_init_impl`, `f7_set_s16_impl`, `f7_set_u16_impl`, `f7_set_s32`, `f7_set_u32`, `f7_set_float`, `f7_set_double_impl`, `f7_set_pdouble`, `f7_get_float`, `f7_get_double`, `f7_get_s*`, `f7_get_u*`, plus aliases to `f7_extendsfdf2`, `f7_fixdfsi`, `f7_fixdfdi`, `f7_fixunsdfsi`, `f7_fixunsdfdi`, `f7_truncdfsf2`.
- Comparison family: `f7_cmp_unordered`, `cmp_u8`, `f7_cmp_abs`, `f7_cmp`, `f7_lt_impl`, `f7_le_impl`, `f7_gt_impl`, `f7_ge_impl`, `f7_ne_impl`, `f7_eq_impl`, `f7_unord_impl`.
- Arithmetic/core math: `f7_mulx`, `f7_mul`, `f7_square`, `f7_addsub`, `f7_add`, `f7_sub`, `f7_madd_msub`, `f7_madd`, `f7_msub`, `f7_divx`, `f7_div`, `f7_div1`, `f7_fmod`, `f7_ldexp`, `f7_truncx`, `f7_floor`, `f7_trunc`, `f7_ceil`, `f7_round`, `f7_minmax`.
- Polynomial/table-driven functions: `f7_horner`, `f7_logx`, `f7_exp`, `f7_pow10`, `f7_cbrt`, `f7_pow`, `f7_powi`, `f7_sincos`, `f7_sin`, `f7_cos`, `f7_tan`, `f7_cotan`, `f7_sinhcosh`, `f7_sinh`, `f7_cosh`, `f7_tanh`, `f7_atan`, `f7_atan2`, `f7_asinacos`, `f7_asin`, `f7_acos`.
- Debug utilities outside `IN_LIBGCC2`: `f7_put_CDEF`, `f7_put_C`, `f7_dump_mant`, `f7_dump`.

## Control Flow
The file is a compile-many-times source, not a single runtime unit. Each `#ifdef F7MOD_<name>_` block contains one implementation module. Early sections handle representation construction and conversion to/from standard integer and floating formats. Middle sections implement comparison classification, fused/minmax-style selection, multiplication/addition/division kernels, and rounding/truncation behavior. Later sections pull in constant objects and coefficient arrays via `libf7-constdef.h` and `libf7-array.def`, then build higher functions on top: `f7_logx` and `f7_exp` use table-driven approximations, `f7_sincos` and `f7_atan` use dedicated coefficient sets plus range reduction, and inverse/hyperbolic functions layer on the same primitives. Optional non-libgcc blocks provide human-readable dumps and C-literal emitters for testing and coefficient generation.

## Dependencies
- Includes `libf7.h`, which defines the `f7_t` format, inline asm hooks, and constant declarations.
- Uses coefficient and constant includes `libf7-constdef.h` and `libf7-array.def`.
- Depends on assembly primitives declared in `libf7.h`, including mantissa operations, normalization, integer conversion helpers, and `f7_div_asm`.
- Build behavior depends heavily on `F7MOD_*`, `USE_LPM`, `USE_LD`, and target float-size macros such as `__SIZEOF_DOUBLE__` and `__SIZEOF_LONG_DOUBLE__`.

## Integration Points
- Exports prefixed `f7_*` implementations that are later wrapped by assembly shims into libgcc/libm symbol names.
- Shares constants and coefficient data with `libf7-const.def` and `libf7-array.def`.
- Uses alias macros to provide standard libgcc conversion entry points and libm-style aliases without duplicating implementations.
- The debug/output sections integrate with development and coefficient-inspection workflows rather than production libgcc runtime use.

## Risks
- This file mixes numerical algorithms, representation conversion, build-time module slicing, and ABI aliasing, so regressions can appear in multiple dimensions at once.
- Many routines depend on assembly helpers for normalization and primitive mantissa math; logic changes here must preserve those contracts exactly.
- Table-driven transcendental functions rely on the right coefficient include context; a wrong `ARRAY_NAME` or guard would compile but miscompute.
- Some blocks are intentionally excluded in libgcc builds (`!IN_LIBGCC2`), so behavior observed in standalone testing may differ from the shipped runtime subset.

## Test/Build Signals
- The dense `F7MOD_*` partitioning is the clearest signal that the build produces one-object-per-function modules.
- Alias sites like `ALIAS (f7_set_float, f7_extendsfdf2)` and `ALIAS (f7_pow10, f7_exp10)` show which exported libgcc/libm names piggyback on shared implementations.
- Repeated includes of `libf7-constdef.h` and `libf7-array.def` mark the constant/table generation points for transcendental code.
- Optional dump/pretty-print helpers indicate this source also supports numerical inspection during development, not just final runtime linkage.
