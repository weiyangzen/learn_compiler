# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/c11-atomic-exec-6.c

## Purpose
This runtime test verifies that arithmetic on atomic pointers still scales by the pointed-to type size. It specifically checks that increment, decrement, and compound pointer arithmetic on `_Atomic` pointers produce the same address progression as ordinary pointer arithmetic.

## Important APIs/Data Structures
- `Macro `TEST_POINTER_ADD_SUB` operating on `_Atomic` pointers to 3-element arrays.`
- `Pre/post increment, decrement, `+=`, and `-=` on atomic pointers.`
- `A broad set of element types, including scalar and complex forms.`

## Control Flow
For each element type, the macro builds a `TYPE[3][3]` array, initializes an atomic pointer to the first row, then walks it forward and backward with all four operator forms. After each step the code compares the pointer against the expected row address and aborts on mismatch.

## Dependencies
Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The file exercises language-level atomic pointer arithmetic rather than explicit builtin calls, so it validates the lowering path from `_Atomic` operators to whatever fetch/update primitive GCC chooses. The opening source comment frames the testcase as: Test we do correct thing for adding to / subtracting from a pointer, i.e. that the multiplication by the size of the pointer target type still occurs..

## Risks
Pointer scaling bugs can slip in when atomic operators are rewritten to generic fetch-add forms. The xfail for NVPTX also shows that some targets have known limitations around stack-resident atomics.

## Test/Build Signals
The primary harness mode is `dg-do run `. The test has conditional expected-failure or skip logic for known target limitations, which is part of its stability contract.
