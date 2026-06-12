# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vssrlni.c

## Purpose
This file validates the immediate-form `vssrlni` LSX intrinsics. Its role is to check logical saturating shift-right-and-narrow behavior when the shift distance is encoded as an immediate constant, including the doubleword/quadword source forms and both signed-result and unsigned-result narrowing variants.

## Important APIs and Data Structures
- `__m128i` is the core vector container used for operands and expected values.
- The active intrinsic set is `__lsx_vssrlni_b_h`, `__lsx_vssrlni_bu_h`, `__lsx_vssrlni_h_w`, `__lsx_vssrlni_hu_w`, `__lsx_vssrlni_w_d`, `__lsx_vssrlni_wu_d`, `__lsx_vssrlni_d_q`, and `__lsx_vssrlni_du_q`.
- `ASSERTEQ_64(__LINE__, expected, actual)` provides line-tagged correctness checking.
- The file uses a broad spread of immediate literals, which is part of the substantive coverage because immediate encoding and range handling are compiler responsibilities.

## Control Flow
`main()` is a long flat series of independent tests. Each test writes operand lanes, selects a literal shift amount, invokes one `vssrlni` intrinsic, and compares the result to a precomputed vector. The control flow never loops or branches in the source; the test strategy is “many isolated examples” rather than “few generic generators.”

The case mix emphasizes:
- zero and all-ones baselines,
- shifts that should saturate into destination maxima,
- shifts that should underflow to zero,
- and cases where high-lane source bits survive only after the immediate logical shift.

## Dependencies
- `../simd_correctness_check.h` for assertions.
- `<lsxintrin.h>` for LSX intrinsics.
- DejaGNU compile flags `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Integrates into GCC’s LoongArch LSX testsuite as immediate-form coverage for the logical saturating narrow family.
- Exercises cooperation between the C intrinsic parser, constant-immediate handling, and the backend instruction selector.
- Complements `lsx-vssrln.c` by covering the same family with immediates instead of vector-provided shift counts.

## Risks
- The file checks accepted immediates semantically but does not separately document the ISA rule that makes each literal valid or how excessive values are normalized.
- Similar filenames across `vssran`, `vssrarn`, `vssrln`, and their immediate forms create maintenance risk if updates are applied to the wrong family.
- The test is execution-based only; it does not guarantee a specific opcode spelling in the generated assembly.
- The vector initialization method still depends on the explicit aliasing-relaxation compile flag and a 64-bit `unsigned long`.

## Test/Build Signals
- Successful compilation under `-mlsx` indicates the compiler exposes the `vssrlni` intrinsic family correctly.
- Successful execution means all `ASSERTEQ_64` comparisons pass and the program returns `0`.
- Failure localization is expected through the line number attached to each assertion.
- No build-time diagnostic checks or assembly scans are requested; the main signal is runtime agreement with expected logical saturating narrow results.
