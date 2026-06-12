# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/func-vararg-alternate.h

## Purpose
This decimal floating point testcase targets GCC support for decimal floating syntax, conversions, ABI handling, builtins, or arithmetic semantics around `_Decimal32`, `_Decimal64`, and `_Decimal128`. The source comment identifies the focus as: Simple test of vararg passing for problematic types with and without double values passed between them. The header exists as shared testsuite support, so its purpose is to define macros, declarations, or token layouts consumed by sibling translation units.

## Important APIs/Data Structures
Primary callable entry points or helpers: `compare`, `bar0`, `bar1`, `bar2`, `doit`. Named aggregate tags referenced in the file: `union U`, `union U`, `union U`, `union U`, `union U`. GCC-specific builtin hooks used directly: `__builtin_abort`. Included support headers: `dfp-dbg.h`, `stdarg.h`.

## Control Flow
The file is organized around helper routine(s) such as `compare`, `bar0`, `bar1`, `bar2`, `doit`, with the testsuite harness treating successful compilation, dump matching, or runtime completion as the pass condition. Explicit loop count in the source body: 6, which matters because loop form often drives optimizer, OpenACC, or debug-info behavior in these tests. Conditional checks appear 2 time(s), typically to encode pass/fail guards, target skips, or edge-case branches.

## Dependencies
Source-level dependencies: `dfp-dbg.h`, `stdarg.h`. Builtin usage makes GCC front-end parsing and expansion semantics part of the dependency surface, not just libc behavior.

## Integration Points
The primary integration point is textual inclusion by neighboring tests, so the header influences multiple translation units without owning a standalone execution path. It also participates in a local support layer shared with sibling tests, which is how common macros and helper declarations are propagated across the family.

## Risks
Runtime failures are intentionally abrupt, so they provide limited debugging context unless surrounding support macros are enabled in verbose modes. Because this is shared support code, a small edit can invalidate many sibling tests simultaneously.

## Test/Build Signals
Runtime success is indicated by reaching normal termination without triggering the explicit abort/failure path.
