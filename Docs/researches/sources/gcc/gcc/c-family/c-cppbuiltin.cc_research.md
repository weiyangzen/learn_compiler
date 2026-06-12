# Research: sources/gcc/gcc/c-family/c-cppbuiltin.cc

## Purpose

`c-cppbuiltin.cc` defines the builtin preprocessor macros exposed by GCC C-family front ends. Its job is to translate front-end language mode, target capabilities, runtime/ABI choices, math semantics, type properties, and selected library-facing backend data into `cpp_define` / `cpp_undef` operations on libcpp. The file is the implementation behind macros such as `__INT_MAX__`, `__FLT_EVAL_METHOD__`, `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_8`, C++ feature-test macros, and many target or libgcc internal defines.

## Important APIs/data structures

- Public entry points:
- `void c_cpp_builtins (cpp_reader *pfile)`: main registration hook invoked during preprocessing/front-end startup.
- `void c_cpp_builtins_optimize_pragma (cpp_reader *, tree, tree)`: updates optimization-related macros when pragma-controlled options change.
- `void builtin_define_std (const char *macro)`, `builtin_define_with_value`, `builtin_define_with_int_value`, `builtin_define_type_sizeof`: helper APIs shared with the rest of the C-family front end.
- `diagnostics::option_id get_option_for_builtin_define (const char *name)`: maps selected builtin macros back to command-line options for diagnostics.
- Macro-definition helpers:
- `builtin_define_float_constants`
- `builtin_define_decimal_float_constants`
- `builtin_define_fixed_point_constants`
- `builtin_define_stdint_macros`
- `builtin_define_constants`
- `builtin_define_type_max`, `builtin_define_type_minmax`, `builtin_define_type_width`
- Capability helpers:
- `mode_has_fma`
- `cpp_atomic_builtins`
- `c_cpp_flt_eval_method_iec_559`
- `cpp_iec_559_value`
- `cpp_iec_559_complex_value`
- Lazy data structure:
- `lazy_hex_fp_value_struct { hex_str, mode, digits, fp_suffix }`
- `lazy_hex_fp_values[]` plus callback `lazy_hex_fp_value` defer expensive decimal rendering of floating-point macros like `__DBL_MAX__`.

## Control flow

The dominant control path is `c_cpp_builtins`:

1. Exit early on `flag_undef`, because `-undef` suppresses target-specific builtin defines.
2. Register language-independent and encoding-related macros, then C++-specific dialect and feature-test macros when `c_dialect_cxx()` is true.
3. Emit library/header-facing integer and width macros, then `stdint.h` support macros through `builtin_define_stdint_macros`.
4. Compute IEEE-754 exposure macros using target format metadata, excess-precision policy, and math-option state.
5. Emit floating, decimal floating, and fixed-point constants using target type nodes and mode formats.
6. If `flag_building_libgcc` is set, emit an additional block of libgcc-internal capability and section macros.
7. Emit miscellaneous runtime, ABI, atomic, OpenMP/OpenACC, stack protector, exception, target CPU/OS/object-format, and declspec compatibility macros.

Supporting flows:

- `builtin_define_float_constants` computes `float.h`-style values from `REAL_MODE_FORMAT` data, sometimes routing through `builtin_define_with_hex_fp_value`.
- `builtin_define_with_hex_fp_value` chooses lazy expansion when possible; otherwise it parses an exact hexadecimal constant and re-renders it as decimal for modes where hexadecimal literals are undesirable or diagnostically noisy.
- `cpp_atomic_builtins` probes compile-time `HAVE_*compare_and_swap*` macros and type sizes to set C11/C++11 lock-free atomic defines.
- `c_cpp_builtins_optimize_pragma` compares old and new optimization flags and incrementally defines or undefines macros such as `__FAST_MATH__`, `__FINITE_MATH_ONLY__`, `__ROUNDING_MATH__`, and related indicators.

## Dependencies

- Core GCC headers: `target.h`, `c-common.h`, `memmodel.h`, `tm_p.h`, `stor-layout.h`, `flags.h`, `output.h`, `debug.h`, `common/common-target.h`, `cppbuiltin.h`, `configargs.h`.
- Heavy dependency on libcpp interfaces: `cpp_reader`, `cpp_define`, `cpp_undef`, `cpp_define_formatted`, `cpp_warn`, `cpp_define_lazily`, and callback registration through `cpp_get_callbacks`.
- Uses globally initialized front-end type nodes from `c-common.h` and backend target hooks such as `targetm.c.excess_precision`, `targetm.fixed_point_supported_p`, `targetm.decimal_float_supported_p`, `targetm.have_speculation_safe_value`, and `targetm.atomic_test_and_set_trueval`.
- Consumes many global option flags and language-mode variables, including `flag_iso`, `cxx_dialect`, `flag_char8_t`, `flag_openmp`, `flag_stack_protect`, `flag_building_libgcc`, and floating-point optimization flags.

## Integration points

- The generated macros are consumed by user source, system headers (`float.h`, `limits.h`, `stdint.h`, `stddef.h`, `decfloat.h`), libstdc++, libgcc, libgcov, and target-specific assembly/preprocessor code.
- The file is the implementation counterpart to declarations in `c-common.h`, especially the builtin define helpers and the `c_cpp_builtins` entry point.
- Target backends plug in through `TARGET_CPU_CPP_BUILTINS`, `TARGET_OS_CPP_BUILTINS`, `TARGET_OBJFMT_CPP_BUILTINS`, and numerous `targetm` hooks.
- Diagnostics integrate through `cpp_warn` and `get_option_for_builtin_define`, allowing warnings when users redefine feature macros whose existence depends on options like `-fopenmp`.

## Risks

- The file is highly option-sensitive. Seemingly small changes to macro conditions can break system headers, libstdc++ feature probing, or configure-time tests in downstream builds.
- Many macros encode ABI or target facts; incorrect values can cause silent miscompilation in libraries that trust the preprocessor contract.
- Lazy floating-macro expansion improves startup cost but adds statefulness through `lazy_hex_fp_values[]` and a libcpp callback; bugs there can surface only when a macro is first referenced.
- IEEE-754 exposure logic combines front-end flags, backend format data, and standard-mode rules. This is easy to regress because “supported target format” and “standard-conforming observable semantics” are treated separately.
- `flag_building_libgcc` adds a second audience with internal macro names and stronger coupling to backend details, so refactors must preserve those internal contracts too.

## Test/build signals

- Preprocessor tests that inspect builtin macro sets under different `-std`, `-f`, target, and pragma combinations are the most direct validation.
- Header tests for `float.h`, `limits.h`, `stdint.h`, `stddef.h`, and C++ feature-test macros provide strong downstream signals.
- GCC bootstrap and target-library builds are important because many emitted macros are consumed during compiler and runtime self-builds.
- Regressions often appear as changed `-dM` output, feature-test macro mismatches, or target-library compile failures rather than localized unit-test crashes.
