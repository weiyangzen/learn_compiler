# Research: sources/gcc/gcc/testsuite/c-c++-common/Waddress-3.c

## Purpose
This file exercises `-Waddress` on array expressions, member arrays, and indexed elements to ensure GCC warns when statically non-null array addresses are compared to zero or used as boolean conditions.

## Important APIs/data structures
- It defines `intptr_t` and `uintptr_t` aliases and, in C mode, `bool`.
- `struct S` contains plain pointers plus one- and two-dimensional pointer arrays, with globals `s` and `p`.
- External arrays `a1`, `a2`, and `ax` provide objects for global and member-array address tests.
- Functions `test_array_eq_0`, `test_array_neq_0`, `test_member_array_eq_0`, and `test_member_array_neq_0` encode many annotated warning and non-warning cases.

## Control flow
Each test function calls `T(...)` on a series of expressions. Casts to `intptr_t`/`uintptr_t` are expected to suppress the warning, while raw array-to-pointer decay, address-of expressions, and equivalent pointer-type casts should still trigger `-Waddress`.

## Dependencies
The file depends on the warning logic in the C and C++ front ends and on DejaGnu directives embedded in comments. It intentionally avoids library headers by using builtin integer typedef macros.

## Integration points
This test broadens `-Waddress` coverage beyond plain scalar objects to array and subarray expressions, including struct members. It documents the intended distinction between integer reinterpretation and pointer comparisons.

## Risks
Array decay and address folding are subtle, so optimizer or frontend folding changes can easily alter which expressions look obviously non-null. The test guards against losing warnings for array-derived addresses while preserving suppression for explicit integer casts.

## Test/build signals
Successful compilation requires the annotated warnings to appear on the intended expressions and stay absent on the suppression cases. There is no runtime component.
