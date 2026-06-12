# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/func-vararg-mixed.c

## Purpose
This decimal floating point testcase targets GCC support for decimal floating syntax, conversions, ABI handling, builtins, or arithmetic semantics around `_Decimal32`, `_Decimal64`, and `_Decimal128`. The source comment identifies the focus as: C99 6.5.2.2 Function calls. Test passing varargs of the combination of decimal float types and other types. The file is a self-contained testsuite input whose declarations, directives, and local assertions encode the entire scenario under test.

## Important APIs/Data Structures
Primary callable entry points or helpers: `vararg_d32`, `vararg_d64`, `vararg_d128`, `vararg_int`, `vararg_double`, `main`. Included support headers: `stdarg.h`, `dfp-dbg.h`.

## Control Flow
Runtime-oriented cases funnel through `main`, which sets up the inputs, executes the narrow scenario under test, and aborts or returns when an invariant fails. Conditional checks appear 5 time(s), typically to encode pass/fail guards, target skips, or edge-case branches.

## Dependencies
Source-level dependencies: `stdarg.h`, `dfp-dbg.h`.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. It also participates in a local support layer shared with sibling tests, which is how common macros and helper declarations are propagated across the family.

## Risks
Runtime failures are intentionally abrupt, so they provide limited debugging context unless surrounding support macros are enabled in verbose modes.

## Test/Build Signals
Runtime success is indicated by reaching normal termination without triggering the explicit abort/failure path.
