# Research: sources/gcc/config/ax_check_define.m4

## Purpose
`ax_check_define.m4` imports small Autoconf Archive helpers for checking whether a preprocessor symbol or function is available, either globally or from a named header.

## Important APIs/data structures
It defines `AC_CHECK_DEFINE`, `AX_CHECK_DEFINE`, and `AX_CHECK_FUNC`, plus aliases `AC_CHECK_DEFINED` and `AX_CHECK_DEFINED`. Each macro uses an `ac_cv_*` cache variable derived from the queried symbol.

## Control flow
`AC_CHECK_DEFINE` and `AX_CHECK_DEFINE` compile a short program that intentionally fails unless the target macro is defined. `AX_CHECK_FUNC` performs a link test around a function declaration and function-pointer comparison. Each macro updates a cache variable and then executes caller-supplied `ACTION-IF-FOUND` or `ACTION-IF-NOT-FOUND`.

## Dependencies
It depends on standard Autoconf primitives such as `AC_COMPILE_IFELSE`, `AC_LINK_IFELSE`, `AS_VAR_PUSHDEF`, and active language/compiler settings.

## Integration points
Configure scripts use these helpers when ordinary `AC_CHECK_*` macros are not enough, especially for feature-test macros and header-specific definitions.

## Risks
The compile tests are intentionally simple and can be affected by prior `CPPFLAGS`, feature-test macro ordering, or headers that require additional includes. `AX_CHECK_FUNC` only proves link visibility, not semantic correctness.

## Test/build signals
Signals appear as configure cache entries like `ac_cv_defined_*` or `ac_cv_func_*`, along with the caller's follow-on actions, substituted flags, or `AC_DEFINE` results.
