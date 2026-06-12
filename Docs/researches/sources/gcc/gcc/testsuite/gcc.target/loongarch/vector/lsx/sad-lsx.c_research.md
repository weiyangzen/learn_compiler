# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/sad-lsx.c

## Purpose
This file checks that GCC recognizes sum-of-absolute-differences style loops on signed and unsigned byte arrays and maps them to LSX absolute-difference instructions. It is a compact codegen test for idiom recognition.

## Important APIs/Data Structures
The macro `TEST(SIGN)` generates two global arrays and one function per signedness, producing `f_signed` and `f_unsigned`. The key operation is `__builtin_abs(a[i] - b[i])`, while the final harness scans for `vabsd.bu` and `vabsd.b`.

## Control Flow
Each generated function loops from `0` to `N - 1`, accumulates the absolute difference of one byte pair into a scalar `sum`, and returns it. There are no branches besides the counted loop.

## Dependencies
The file is self-contained and depends on compiler builtin lowering plus the testsuite harness. It is compiled with `-O3 -mlsx`.

## Integration Points
This test reaches GCC's loop idiom recognition and LSX instruction selection paths. It is useful because SAD-style vectorization is a common optimization that depends on both semantic analysis and target-specific pattern support.

## Risks
The test checks for instruction presence, not exact counts or full semantic runtime behavior. A backend could emit the expected mnemonic while still surrounding it with inefficient code, and this file would not object.

## Test/Build Signals
The file is compile-only. The pass condition is that the generated assembly contains both `vabsd.bu` and `vabsd.b`.
