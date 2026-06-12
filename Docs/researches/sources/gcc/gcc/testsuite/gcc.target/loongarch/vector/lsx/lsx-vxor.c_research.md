# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vxor.c

## Purpose
This file is a focused correctness test for LSX vector XOR. It verifies that `__lsx_vxor_v` produces exact bitwise results for zeros, all-ones values, and mixed literal patterns.

## Important APIs/Data Structures
`__m128i` is the only meaningful vector type in the exercised code. The main API is `__lsx_vxor_v`, and `ASSERTEQ_64` checks the full vector output after each operation.

## Control Flow
`main` contains a short series of independent test cases. Each case initializes two vectors, computes their XOR, and compares the result to a literal reference value.

## Dependencies
The file includes `<lsxintrin.h>` and `../simd_correctness_check.h`. It is built with `-mlsx -w -fno-strict-aliasing`, consistent with the rest of the LSX intrinsic tests.

## Integration Points
This test covers a fundamental logical builtin in the LoongArch backend. Because XOR is used as a building block in many later optimizations, keeping this primitive correct matters beyond this single file.

## Risks
Coverage is intentionally small because XOR semantics are simple, but that also means it is not trying to catch every possible register-allocation or scheduling issue. It validates results, not emitted instruction mnemonics.

## Test/Build Signals
The test passes when LSX compilation succeeds and the runtime checks all match. Any mismatch is reported and aborted through `ASSERTEQ_64`.
