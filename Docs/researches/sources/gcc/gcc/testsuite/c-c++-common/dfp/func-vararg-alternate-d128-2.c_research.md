# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/func-vararg-alternate-d128-2.c

## Purpose
This decimal floating point testcase targets GCC support for decimal floating syntax, conversions, ABI handling, builtins, or arithmetic semantics around `_Decimal32`, `_Decimal64`, and `_Decimal128`. The source comment identifies the focus as: Simple test of vararg passing for problematic types with and without double values passed between them. DejaGnu runs it as a `run { target { { i?86-*-* x86_64-*-*` testcase, so the file itself is the complete unit under test rather than application code.

## Important APIs/Data Structures
Primary callable entry points or helpers: `main`. Local preprocessor definitions shape the test behavior: `DTYPE`, `ONE`, `THREE`, `SEVEN`, `ELEVEN`, `INTS`. Included support headers: `func-vararg-alternate.h`. Harness control primitives present: `dg-do`, `dg-options`.

## Control Flow
Runtime-oriented cases funnel through `main`, which sets up the inputs, executes the narrow scenario under test, and aborts or returns when an invariant fails.

## Dependencies
Source-level dependencies: `func-vararg-alternate.h`. Compiler-option dependencies are explicit: `"-mpreferred-stack-boundary=2"`.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations. It also participates in a local support layer shared with sibling tests, which is how common macros and helper declarations are propagated across the family.

## Risks
Target-specific gating means failures may only appear on certain ABIs or backends, which raises reproduction cost.

## Test/Build Signals
Primary harness mode: `run { target { { i?86-*-* x86_64-*-*`. Compiler flags under test: `"-mpreferred-stack-boundary=2"`. Runtime success is indicated by reaching normal termination without triggering the explicit abort/failure path.
