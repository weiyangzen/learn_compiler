# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvadd.c

## Purpose
This file is a GCC LASX testsuite correctness case for the plain packed add intrinsics. It verifies that `__lasx_xvadd_*` produces the expected per-lane sums for byte, halfword, word, doubleword, and quadword element widths when compiled with LASX enabled. The test is structured as a runtime oracle: each case materializes two 256-bit input vectors, computes an intrinsic result, and compares it to a hard-coded expected vector.

## Important APIs and Data Structures
- `__lasx_xvadd_b`, `__lasx_xvadd_h`, `__lasx_xvadd_w`, `__lasx_xvadd_d`, `__lasx_xvadd_q`: LASX intrinsics under test, covering progressively wider element sizes.
- `ASSERTEQ_64(__LINE__, expected, actual)`: validation macro from `../simd_correctness_check.h` used after every intrinsic call to compare 256-bit values in 64-bit chunks and tag failures with the source line.
- `__m256i`: primary vector container used for all input, output, and expected values.
- Reinterpret-style stores like `*((unsigned long *)&__m256i_op0[3]) = ...`: the test’s mechanism for writing deterministic 64-bit lane payloads into the vector object.
- DG directive `/* { dg-options "-mlasx -w -fno-strict-aliasing" } */`: ensures LASX code generation is enabled, warnings are suppressed, and strict-aliasing assumptions are disabled to tolerate the test’s memory-punning setup.

## Control Flow
`main` is a linear sequence of independent test vectors with no helper abstraction. The file first declares a broad set of vector and scalar temporaries, although most scalars are unused boilerplate shared across generated LASX tests. It then groups cases by intrinsic family:
- `__lasx_xvadd_b` cases start near lines 30-121.
- `__lasx_xvadd_h` cases span roughly lines 135-361.
- `__lasx_xvadd_w` cases span roughly lines 375-481.
- `__lasx_xvadd_d` cases span roughly lines 495-616.
- `__lasx_xvadd_q` cases span roughly lines 630-721.

Within each block, the pattern is constant: populate `op0`, populate `op1`, populate `result`, invoke the intrinsic, then call `ASSERTEQ_64`. Coverage emphasizes zero vectors, all-ones vectors, mixed sign patterns, carry propagation, and width-specific wraparound behavior.

## Dependencies
- `../simd_correctness_check.h` provides the assertion/checking infrastructure that turns mismatches into test failures.
- `<lasxintrin.h>` provides the LASX intrinsic declarations and vector types.
- GCC’s DejaGnu testsuite harness consumes the DG options and treats a nonzero/failing execution as a regression signal.

## Integration Points
This file integrates with the LoongArch LASX target testsuite as a runtime validation node. The compiler must accept the LASX intrinsic syntax, lower each call to the intended backend expansion, and preserve the exact arithmetic semantics seen by `ASSERTEQ_64`. Because the test is organized by width, it also serves as a quick regression detector for instruction selection or RTL expansion bugs that affect only specific lane sizes.

## Risks
- The vector initialization style depends on aliasing through `unsigned long *`; the explicit `-fno-strict-aliasing` flag mitigates optimizer miscompilation risk, but the test is still intentionally low-level.
- The file contains many repeated cases and very little naming context, so updating expectations after an ISA or intrinsic semantic change would be error-prone.
- Assertions compare only final bit patterns, so the test is strong on correctness but weak on diagnosing which intermediate lowering rule failed.
- Declared but unused locals are harmless under `-w`, but they obscure the minimal data actually needed by the test.

## Test and Build Signals
- Build signal: successful compilation requires LASX support via `-mlasx` and successful parsing of all `__lasx_xvadd_*` intrinsic calls.
- Runtime signal: every case must satisfy `ASSERTEQ_64`; a mismatch reports the failing source line.
- Coverage signal: line-grouped intrinsic calls show explicit exercise of all five add widths, with many cases per width rather than a single smoke test.
