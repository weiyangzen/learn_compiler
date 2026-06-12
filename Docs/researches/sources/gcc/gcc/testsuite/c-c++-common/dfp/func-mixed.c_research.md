# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/func-mixed.c

## Purpose
This decimal floating point testcase targets GCC support for decimal floating syntax, conversions, ABI handling, builtins, or arithmetic semantics around `_Decimal32`, `_Decimal64`, and `_Decimal128`. The source comment identifies the focus as: C99 6.5.2.2 Function calls. Test scalar passing and return values involving decimal floating point types. The file is a self-contained testsuite input whose declarations, directives, and local assertions encode the entire scenario under test.

## Important APIs/Data Structures
Primary callable entry points or helpers: `arg0_32`, `arg1_32`, `arg2_32`, `arg3_32`, `arg4_32`, `arg5_32`, `arg0_64`, `arg1_64`, `arg2_64`, `arg3_64`, and 9 more. Included support headers: `dfp-dbg.h`. Harness control primitives present: `dg-options`.

## Control Flow
Runtime-oriented cases funnel through `main`, which sets up the inputs, executes the narrow scenario under test, and aborts or returns when an invariant fails. Conditional checks appear 18 time(s), typically to encode pass/fail guards, target skips, or edge-case branches.

## Dependencies
Source-level dependencies: `dfp-dbg.h`. Compiler-option dependencies are explicit: `"-Wall"`.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. It also participates in a local support layer shared with sibling tests, which is how common macros and helper declarations are propagated across the family.

## Risks
Runtime failures are intentionally abrupt, so they provide limited debugging context unless surrounding support macros are enabled in verbose modes.

## Test/Build Signals
Compiler flags under test: `"-Wall"`. Runtime success is indicated by reaching normal termination without triggering the explicit abort/failure path.
