# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvbitseti.c

## Purpose
This program validates immediate-form LASX bit-set intrinsics, ensuring one constant-position bit is set per lane for byte, halfword, word, and doubleword operations.

## Important APIs/data structures
- `__lasx_xvbitseti_b`, `__lasx_xvbitseti_h`, `__lasx_xvbitseti_w`, `__lasx_xvbitseti_d`
- `__m256i` operand/result vectors
- `ASSERTEQ_64(__LINE__, expected, actual)` from the shared harness
- A range of immediate bit positions such as `0x1`, `0x14`, `0x23`, `0x2a`, and `0xb`

## Control flow
`main` executes 35 explicit test cases in sequence. Each one fills `__m256i_op0`, computes the expected value after setting a constant bit within each lane, calls one `__lasx_xvbitseti_*` intrinsic, and verifies the result. The set includes zero vectors, saturated vectors, partially populated lanes, and boundary-style immediates that emphasize lane-width-specific encoding behavior.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC DejaGnu target-test support for LoongArch LASX compilation

## Integration points
This file is the immediate-form companion to `lasx-xvbitset.c` inside the LASX testsuite. It probes constant-operand builtin lowering, immediate encoding, and semantic correctness of bit-setting without needing a selector vector register.

## Risks
- The test does not distinguish between direct instruction emission and a semantically equivalent helper sequence.
- Immediate samples are selective.
- The boilerplate unused locals and manual hex expectations increase visual noise for reviewers.

## Test/build signals
- Build signal: compiler acceptance under `-mlasx` indicates the immediate intrinsics are wired up.
- Pass signal: all 35 `ASSERTEQ_64` checks succeed.
- Suite signal: together with the variable-index version, this file closes the bit-set coverage matrix for the subset.
