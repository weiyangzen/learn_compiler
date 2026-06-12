# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/c11-atomic-exec-3.c

## Purpose
This runtime C11 test checks the semantics of atomic increment and decrement operators. It verifies both the value produced by the expression and the updated stored value for pre/post forms across many arithmetic types and an atomic pointer case.

## Important APIs/Data Structures
- `Macros `TEST_INCDEC`, `TEST_INCDEC_ARITH`, and `TEST_ALL_INCDEC_ARITH`.`
- `Pre-increment, pre-decrement, post-increment, and post-decrement on atomic arithmetic and pointer types.`
- `Pointer case validated with a small integer array.`

## Control Flow
`test_incdec` expands the macros for several representative starting values, then runs explicit pointer checks on an atomic `int *`. Any incorrect pre/post result or final value triggers `abort`.

## Dependencies
Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The file validates the front end's lowering of `++` and `--` on `_Atomic` objects, including the distinction between returned value and stored value. The opening source comment frames the testcase as: Test for _Atomic in C11.  Basic execution tests for atomic increment and decrement..

## Risks
Pre/post operator lowering is easy to regress because it must preserve both sequencing and conversion semantics. Pointer arithmetic adds another place where scaling can go wrong.

## Test/Build Signals
The primary harness mode is `dg-do run `.
