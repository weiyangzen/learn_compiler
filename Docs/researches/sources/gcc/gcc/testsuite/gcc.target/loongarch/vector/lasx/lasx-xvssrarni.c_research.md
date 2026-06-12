# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvssrarni.c

## Purpose
This file tests the LASX `xvssrarni` intrinsic family in GCC’s LoongArch testsuite. It verifies saturating, rounding, arithmetic narrowing operations where the shift amount is encoded as an immediate operand, ensuring both the compiler’s intrinsic front end and generated instruction semantics remain correct for a large set of fixed vector cases.

## Important APIs/Data Structures
- `__m256i` is the active vector container used for all inputs, expected values, and outputs.
- The exercised LASX intrinsics are `__lasx_xvssrarni_b_h`, `__lasx_xvssrarni_bu_h`, `__lasx_xvssrarni_h_w`, `__lasx_xvssrarni_hu_w`, `__lasx_xvssrarni_w_d`, `__lasx_xvssrarni_wu_d`, `__lasx_xvssrarni_d_q`, and `__lasx_xvssrarni_du_q`.
- `ASSERTEQ_64(__LINE__, expected, actual)` provides runtime verification.
- Immediate constants such as `0x23`, `0x4`, `0x5d`, and `0x6c` are part of the API contract being tested, because these intrinsics require compile-time immediates.
- As in adjacent tests, vector contents are assembled by writing 64-bit words through `unsigned long *` casts into `__m256i` storage.

## Control Flow
`main()` executes as one long sequence of independent cases. For each case:
1. The test initializes `__m256i_op0`, `__m256i_op1`, and `__m256i_result` with literal 64-bit chunks.
2. It invokes one `xvssrarni` intrinsic with a specific immediate shift.
3. It validates the result via `ASSERTEQ_64`.

The file contains no abstraction around this pattern. What varies per block is the intrinsic variant, the encoded immediate, and the choice of input constants. The cases cover zero behavior, negative patterns, saturation to signed or unsigned limits, and shifts across multiple element widths up to qword-to-doubleword narrowing.

## Dependencies
- `../simd_correctness_check.h` for assertions.
- `<lasxintrin.h>` for LASX types and intrinsic declarations.
- DejaGNU compile options `-mlasx -w -fno-strict-aliasing`, which are important because the test uses aliasing-based vector initialization and targets LASX code generation explicitly.

## Integration Points
This file plugs into the GCC testsuite as a standalone executable regression test. It interacts with:
- The LoongArch LASX intrinsic implementation in the compiler front end and backend.
- The shared SIMD assertion infrastructure used by neighboring vector tests.
- The testsuite runner that compiles and executes the program with DejaGNU options.

Relative to `lasx-xvssrarn.c`, this file broadens coverage by validating the immediate-operand forms, including `d_q` and `du_q` variants that are only meaningful in the immediate family.

## Risks
- Immediate operands are encoded as raw literals with no explanation, so the file is sensitive to transcription mistakes that are hard to audit by inspection.
- The same template noise appears here: many scalar and floating-vector locals are unused, which obscures the true data dependencies.
- Because every case is handwritten, maintenance cost is high and semantic gaps are easy to miss if a new architectural corner case emerges.
- The aliasing-based lane initialization depends on the preserved compile flag and on assumptions about 64-bit chunk layout.

## Test/Build Signals
- Build signal: compilation must succeed with LASX enabled and with immediate operands accepted in the intrinsic calls.
- Runtime signal: each `ASSERTEQ_64` guard must match the expected packed vector exactly.
- Coverage signal: the file is 1159 lines long and spans eight `xvssrarni` entry points, indicating this is one of the denser immediate-form regression files in the LASX narrowing test set.
