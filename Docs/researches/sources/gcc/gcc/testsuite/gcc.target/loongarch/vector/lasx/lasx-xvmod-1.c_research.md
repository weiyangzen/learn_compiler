# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvmod-1.c

## Purpose
This file tests signed LASX vector remainder operations. It verifies that GCC emits correct code for `xvmod` intrinsics across byte, halfword, word, and doubleword element sizes using signed arithmetic semantics.

## Important APIs/Data Structures
- `__m256i` is the only vector type that participates in the comparisons.
- `__lasx_xvmod_b`, `__lasx_xvmod_h`, `__lasx_xvmod_w`, `__lasx_xvmod_d`: signed vector modulo intrinsics under test.
- `ASSERTEQ_64(__LINE__, expected, actual)`: validates each intrinsic result against a precomputed 256-bit expected vector.
- The file uses direct 64-bit stores into vector objects to define packed lane patterns, including all-zero, all-ones, mixed positive/negative, and divisor edge cases.

## Control Flow
- `main` is a linear sequence of 25 independent cases.
- For each case, the file initializes `__m256i_op0` and `__m256i_op1`, computes `__m256i_out = __lasx_xvmod_* (...)`, and compares it with `__m256i_result`.
- Early cases emphasize signed byte and halfword behavior with `-1`, `0`, and mixed-sign divisors.
- Mid-file cases stress signed word remainder behavior across repeated patterns and zero numerators.
- Final cases move to signed doubleword modulo, including equal operands, zero dividends, and mixed wide operands.
- `main` returns `0` if all assertions hold.

## Dependencies
- `../simd_correctness_check.h` for the vector equality assertion macro.
- `<lasxintrin.h>` for LASX intrinsics and type definitions.
- DejaGnu compile flags `-mlasx -w -fno-strict-aliasing` for LASX enablement and to legalize the aliasing-heavy test style.

## Integration Points
- Serves as a backend regression test in the GCC LoongArch LASX testsuite.
- Confirms signed modulo lowering for multiple operand widths, which is relevant to builtin expansion, instruction selection, and execution semantics.
- Shares the same harness and structural template as adjacent LASX arithmetic tests, making it easy to compare failures across operations.

## Risks
- Division-by-zero behavior is not explicitly exercised; all modulo cases use nonzero divisors, so zero-divisor codegen issues are out of scope.
- Expected values are embedded as literals with no derivation in the source, which makes future maintenance error-prone.
- Signed remainder corner cases such as the minimum negative value modulo `-1` may not be covered exhaustively.

## Test/Build Signals
- Build signal: successful compilation requires working LASX intrinsic declarations and LoongArch LASX target support.
- Runtime signal: `ASSERTEQ_64` failures pinpoint the source line for the first mismatching modulo case.
- Coverage signal: this file is explicitly the signed half of the modulo family; unsigned coverage is split into `lasx-xvmod-2.c`.
