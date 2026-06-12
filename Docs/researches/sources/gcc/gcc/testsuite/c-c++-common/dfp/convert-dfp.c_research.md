# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/convert-dfp.c

## Purpose
This decimal floating point testcase targets GCC support for decimal floating syntax, conversions, ABI handling, builtins, or arithmetic semantics around `_Decimal32`, `_Decimal64`, and `_Decimal128`. The source comment identifies the focus as: N1150 5.2 Conversions among decimal floating types and between decimal floating types and generic floating types. C99 6.3.1.5(3) New. Test various conversions involving decimal floating types. The file is a self-contained testsuite input whose declarations, directives, and local assertions encode the entire scenario under test.

## Important APIs/Data Structures
Primary callable entry points or helpers: `main`. GCC-specific builtin hooks used directly: `__builtin_infd32`, `__builtin_infd64`. Local preprocessor definitions shape the test behavior: `__STDC_WANT_DEC_FP__`. Included support headers: `dfp-dbg.h`, `float.h`. Harness control primitives present: `dg-options`.

## Control Flow
Runtime-oriented cases funnel through `main`, which sets up the inputs, executes the narrow scenario under test, and aborts or returns when an invariant fails. Conditional checks appear 12 time(s), typically to encode pass/fail guards, target skips, or edge-case branches.

## Dependencies
Source-level dependencies: `dfp-dbg.h`, `float.h`. Compiler-option dependencies are explicit: `"-O0"`. Builtin usage makes GCC front-end parsing and expansion semantics part of the dependency surface, not just libc behavior.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. It also participates in a local support layer shared with sibling tests, which is how common macros and helper declarations are propagated across the family.

## Risks
Runtime failures are intentionally abrupt, so they provide limited debugging context unless surrounding support macros are enabled in verbose modes.

## Test/Build Signals
Compiler flags under test: `"-O0"`. Runtime success is indicated by reaching normal termination without triggering the explicit abort/failure path.
