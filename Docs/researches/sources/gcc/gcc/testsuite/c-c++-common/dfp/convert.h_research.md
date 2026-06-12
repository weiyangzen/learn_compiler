# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/convert.h

## Purpose
This decimal floating point testcase targets GCC support for decimal floating syntax, conversions, ABI handling, builtins, or arithmetic semantics around `_Decimal32`, `_Decimal64`, and `_Decimal128`. The source comment identifies the focus as: Macros are set up to skip using long double, which doesn't necessarily map to TF mode. If there's a reason to skip those for a test, the test itself can define USE_TF to be zero. The header exists as shared testsuite support, so its purpose is to define macros, declarations, or token layouts consumed by sibling translation units.

## Important APIs/Data Structures
Primary callable entry points or helpers: `REPORT`, `CONVERT_VALID`, `CALL_VALID_NOTF`, `CALL_ZEROES`, `CALL_INF`. GCC-specific builtin hooks used directly: `__builtin_abort`, `__builtin_inf`, `__builtin_isinf`, `__builtin_isnan`, `__builtin_nan`, `__builtin_signbit`. Local preprocessor definitions shape the test behavior: `USE_TF`, `FAILURE`, `FAILURE`, `REPORT`, `REPORT`, `CONVERT_VALID`, `CONVERT_TO_PINF`, `CONVERT_TO_MINF`, `CONVERT_TO_PZERO`, `CONVERT_TO_MZERO`, and 42 more. Included support headers: `dfp-dbg.h`, `stdio.h`.

## Control Flow
The file is organized around helper routine(s) such as `REPORT`, `CONVERT_VALID`, `CALL_VALID_NOTF`, `CALL_ZEROES`, `CALL_INF`, with the testsuite harness treating successful compilation, dump matching, or runtime completion as the pass condition. Conditional checks appear 28 time(s), typically to encode pass/fail guards, target skips, or edge-case branches.

## Dependencies
Source-level dependencies: `dfp-dbg.h`, `stdio.h`. Builtin usage makes GCC front-end parsing and expansion semantics part of the dependency surface, not just libc behavior.

## Integration Points
The primary integration point is textual inclusion by neighboring tests, so the header influences multiple translation units without owning a standalone execution path. It also participates in a local support layer shared with sibling tests, which is how common macros and helper declarations are propagated across the family.

## Risks
Runtime failures are intentionally abrupt, so they provide limited debugging context unless surrounding support macros are enabled in verbose modes. Because this is shared support code, a small edit can invalidate many sibling tests simultaneously.

## Test/Build Signals
Runtime success is indicated by reaching normal termination without triggering the explicit abort/failure path.
