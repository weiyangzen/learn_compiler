# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsrlrn.c

## Purpose
This file is a GCC LSX runtime correctness test for the non-immediate `vsrlrn` intrinsic family. It verifies that logical right-shift-and-narrow operations produce the expected packed 128-bit result when the shift counts come from a second vector operand. The cases focus on zero inputs, all-ones inputs, mixed sign-bit patterns, and values that exercise narrowing boundaries from halfword to byte, word to halfword, and doubleword to word.

## Important APIs and Data Structures
- `__m128i` is the primary test data container. Inputs and expected results are populated by writing two 64-bit halves through `unsigned long *` casts.
- `__lsx_vsrlrn_b_h`, `__lsx_vsrlrn_h_w`, and `__lsx_vsrlrn_w_d` are the operations under test.
- `ASSERTEQ_64(__LINE__, expected, actual)` is the validation hook. The line number makes failures map directly back to the failing vector case.
- `main()` is the whole test harness; the extra `__m128`, `__m128d`, and scalar locals are template residue and are not part of the active logic.

## Control Flow
The file is a straight-line sequence of test vectors inside `main()`. Each block:
1. Assigns lane data into `__m128i_op0`, `__m128i_op1`, and `__m128i_result`.
2. Calls one `__lsx_vsrlrn_*` intrinsic.
3. Compares the produced vector against the expected vector with `ASSERTEQ_64`.
4. Continues to the next case, returning `0` only if every comparison passes.

There is no branching other than whatever the assertion macro does on mismatch. Coverage comes entirely from enumerating representative operand patterns.

## Dependencies
- `../simd_correctness_check.h` for the assertion macro and test support.
- `<lsxintrin.h>` for the LSX intrinsic declarations.
- DejaGNU directive `/* { dg-options "-mlsx -w -fno-strict-aliasing" } */` to force LSX code generation, suppress warnings, and tolerate the aliasing style used to seed vectors.

## Integration Points
- Integrates with the GCC testsuite under `gcc.target/loongarch/vector/lsx`, so it is part of backend validation for LoongArch LSX intrinsic lowering.
- Depends on the compiler recognizing LSX vector types and mapping the intrinsic names to the intended instructions.
- Uses the shared SIMD correctness harness convention seen across LSX tests: explicit vector initialization plus `ASSERTEQ_64` result checking.

## Risks
- The vector setup relies on type punning through `unsigned long *` and on `unsigned long` being 64 bits on the test target; the `-fno-strict-aliasing` flag is compensating for that style.
- The test checks semantic outputs but does not inspect emitted assembly, so a code-generation bug that preserves results through alternate instruction sequences would not be caught here.
- Coverage is representative rather than exhaustive. Shift-count corner cases are sampled, but not every lane-width boundary or masking behavior is enumerated.
- Several declared locals are unused, which is harmless because `-w` suppresses warnings, but it makes the active signal-to-noise ratio lower.

## Test/Build Signals
- Runtime success signal: `main()` returns `0` after all `ASSERTEQ_64` checks pass.
- Runtime failure signal: an assertion failure tagged with the source line of the failing case.
- Build signal: successful compilation requires LSX support and acceptance of the intrinsic interface under `-mlsx`.
- There are no `dg-do`, `dg-final`, or assembler scan directives in this file, so the primary contract is successful execution with correct vector results.
