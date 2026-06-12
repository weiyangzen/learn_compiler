# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/infoleak-uninit-size-2.c

## Purpose
This companion test to `infoleak-uninit-size-1.c` verifies the normal diagnostic path when the size argument to `copy_to_user` is uninitialized and the uninitialized-value warning remains enabled. It demonstrates the intended user-facing warning after the associated crash fix.

## Important APIs/Data Structures
`copy_to_user` is again the only semantically relevant API. The uninitialized variable is `unsigned long n`, passed as the copy length from `test_uninit_size`.

## Control Flow
The function immediately passes uninitialized `n` into `copy_to_user`. Unlike the `-1` variant, this test expects the analyzer to report `use of uninitialized value 'n'` at the callsite.

## Dependencies
The file depends only on the analyzer machinery and the declared `copy_to_user` prototype. It is otherwise self-contained.

## Integration Points
Integration happens via `dg-warning` on the call expression, with `-fanalyzer` enabled. This is a focused regression for diagnostic correctness after ensuring stability in the `-1` variant.

## Risks
If the analyzer starts suppressing the warning in favor of a different diagnostic class, this test will fail. Conversely, if future modeling adds a more specific infoleak warning without preserving the uninitialized-value warning, the expected output may need revision.

## Test/Build Signals
The file should compile and emit exactly the expected uninitialized-value warning on the `copy_to_user` call. No runtime execution is involved.

