# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/dfp-dbg.h

## Purpose
This decimal floating point testcase targets GCC support for decimal floating syntax, conversions, ABI handling, builtins, or arithmetic semantics around `_Decimal32`, `_Decimal64`, and `_Decimal128`. The header exists as shared testsuite support, so its purpose is to define macros, declarations, or token layouts consumed by sibling translation units.

## Important APIs/Data Structures
Primary callable entry points or helpers: `__attribute__`, `printf`. GCC-specific builtin hooks used directly: `__builtin_abort`. Local preprocessor definitions shape the test behavior: `EXTERN`, `EXTERN`, `FAILURE`, `FINISH`, `FAILURE`, `FINISH`.

## Control Flow
The file is organized around helper routine(s) such as `__attribute__`, `printf`, with the testsuite harness treating successful compilation, dump matching, or runtime completion as the pass condition. Conditional checks appear 1 time(s), typically to encode pass/fail guards, target skips, or edge-case branches.

## Dependencies
The testcase is largely self-contained and depends more on GCC semantics plus the testsuite harness than on external headers. Builtin usage makes GCC front-end parsing and expansion semantics part of the dependency surface, not just libc behavior.

## Integration Points
The primary integration point is textual inclusion by neighboring tests, so the header influences multiple translation units without owning a standalone execution path.

## Risks
Runtime failures are intentionally abrupt, so they provide limited debugging context unless surrounding support macros are enabled in verbose modes. Because this is shared support code, a small edit can invalidate many sibling tests simultaneously.

## Test/Build Signals
Runtime success is indicated by reaching normal termination without triggering the explicit abort/failure path.
