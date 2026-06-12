# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvssrlni.c

## Purpose
This file verifies GCC support for LASX `xvssrlni` intrinsics, the immediate-shift members of the saturating, rounding, logical narrowing family. It is structured as a runtime regression test that checks exact vector results for many hand-picked operand and immediate combinations across byte, halfword, word, doubleword, and quadword narrowing forms.

## Important APIs/Data Structures
- `__m256i` is the working vector representation for inputs, expected outputs, and actual outputs.
- The intrinsic set covered is `__lasx_xvssrlni_b_h`, `__lasx_xvssrlni_bu_h`, `__lasx_xvssrlni_h_w`, `__lasx_xvssrlni_hu_w`, `__lasx_xvssrlni_w_d`, `__lasx_xvssrlni_wu_d`, `__lasx_xvssrlni_d_q`, and `__lasx_xvssrlni_du_q`.
- Each intrinsic call includes an immediate shift constant, making the literal operand part of what the test validates.
- `ASSERTEQ_64` from `../simd_correctness_check.h` performs the exact-result comparison.
- Vector state is populated via 64-bit stores into aliased `__m256i` storage.

## Control Flow
The test has one `main()` function with straight-line execution. Every case performs:
1. Constant initialization of `op0`, `op1`, and the expected result.
2. Invocation of one `xvssrlni` intrinsic with a compile-time immediate.
3. An `ASSERTEQ_64` comparison.

There is no dynamic control logic. Behavioral coverage comes from repetition across many blocks that vary immediate values and lane patterns, including all-zero inputs, all-ones inputs, signed-looking negative bit patterns, explicit saturation targets such as `0x7fffffffffffffff`, and mixed values that probe packing of both halves of the result vector.

## Dependencies
- `../simd_correctness_check.h` for runtime validation.
- `<lasxintrin.h>` for LASX type and intrinsic declarations.
- DejaGNU compile flags `-mlasx -w -fno-strict-aliasing` for target enablement, warning suppression, and compatibility with the test’s aliasing style.

## Integration Points
This file participates in the GCC testsuite’s LoongArch LASX intrinsic coverage. It integrates with:
- The compiler’s LASX intrinsic definitions and lowering logic.
- The shared SIMD comparison utilities used by adjacent tests.
- The testsuite runner that compiles and executes target-specific binaries.

Compared with `lasx-xvssrln.c`, this file specifically checks immediate-operand lowering and therefore covers API shapes that require compile-time constant handling by the compiler.

## Risks
- Since immediates and expected outputs are handwritten, a single typo can invalidate a case while still looking superficially plausible.
- The test reveals behavior only through constants and assertions; there is little inline explanation of why a lane should saturate or round in a particular direction.
- Unused template variables remain present here as well, which makes the file longer and less focused than its operational logic.
- Direct writes through aliased pointers rely on the preserved build flags and on the surrounding ABI/layout assumptions used throughout these tests.

## Test/Build Signals
- Build signal: the file must compile cleanly with LASX enabled and with all immediate-form intrinsic calls accepted.
- Runtime signal: every `ASSERTEQ_64` must pass for the test to succeed.
- Coverage signal: the file is 1129 lines long and spans eight immediate-form intrinsics, indicating broad regression coverage for `xvssrlni` semantics and immediate handling.
