# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/c11-atomic-exec-2.c

## Purpose
This runtime test validates compound assignment on C11 atomic objects. It covers arithmetic, bitwise, shift, and pointer-adjustment operators and checks both the expression result and the final stored value.

## Important APIs/Data Structures
- `Macros `TEST_COMPOUND`, `TEST_COMPOUND_ARITH`, and `TEST_COMPOUND_INT`.`
- `Compound assignments over integer, floating, complex, and pointer atomic objects.`
- `Helper functions `test_mult`, `test_div`, `test_mod`, `test_plus`, `test_minus`, `test_lshift`, `test_rshift`, `test_and`, `test_xor`, and `test_or`.`

## Control Flow
Each helper expands the compound-assignment macros over a matrix of operand values and types. Every atomic expression is compared against the equivalent non-atomic computation, and any mismatch aborts immediately.

## Dependencies
Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The testcase sits on the standard-language atomic operator lowering path, especially the compare-exchange loops or fetch-op expansions GCC uses to implement compound assignment. The opening source comment frames the testcase as: Test for _Atomic in C11.  Basic execution tests for atomic compound assignment..

## Risks
Because the file mixes scalars, floating types, complex values, and pointers, it can expose subtle typing or conversion bugs. The operator matrix is broad enough that a regression in one lowering path may only show up in a subset of helpers.

## Test/Build Signals
The primary harness mode is `dg-do run `.
