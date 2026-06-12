# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvbitrevi.c

## Purpose
This file validates the immediate-index LASX bit-reverse intrinsics, ensuring constant bit positions are toggled correctly for byte, halfword, word, and doubleword elements.

## Important APIs/data structures
- `__lasx_xvbitrevi_b`, `__lasx_xvbitrevi_h`, `__lasx_xvbitrevi_w`, `__lasx_xvbitrevi_d`
- `__m256i` vectors used as the sole data operand plus expected/result buffers
- `ASSERTEQ_64(__LINE__, expected, actual)` from the shared harness
- Compile-time immediate arguments such as `0x0`, `0x3e`, `0x29`, and `0x17`

## Control flow
The program is a linear collection of fixed-value test cases. For each case, `main` initializes `__m256i_op0`, records the expected vector after toggling one constant bit in every lane, invokes one `__lasx_xvbitrevi_*` intrinsic, and asserts equality. The 27 assertions are fewer than in the variable-index form, but they still sample all four element widths and include zero vectors, saturated values, and mixed-content lanes.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu handling of the `dg-options` header for LASX-enabled GCC test compilation

## Integration points
Within the LoongArch LASX testsuite, this file verifies builtin expansion for immediate toggle operations. It is particularly relevant to the compiler's constant-operand validation and instruction encoding path, since the bit position is not loaded from a vector register.

## Risks
- Immediate coverage is representative rather than exhaustive.
- The test does not inspect assembly, so encoding regressions that still happen to preserve semantics under a helper sequence would not be distinguished.
- Pointer-cast vector initialization remains sensitive to ABI and aliasing assumptions, mitigated here by the explicit compile flags.

## Test/build signals
- Build signal: the compiler must accept the LASX immediate-form intrinsics under `-mlasx`.
- Pass signal: all 27 `ASSERTEQ_64` checks must succeed.
- Scope signal: this is the immediate companion to `lasx-xvbitrev.c`, with lower case count but identical semantic focus.
