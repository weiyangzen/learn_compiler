# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vhsubw-1.c

## Purpose
This file validates signed widening half-subtract LSX intrinsics. It ensures GCC emits correct signed widening subtraction for byte-to-halfword, halfword-to-word, word-to-doubleword, and doubleword-to-quadword forms.

## Important APIs/data structures
- `__lsx_vhsubw_h_b`, `__lsx_vhsubw_w_h`, `__lsx_vhsubw_d_w`, `__lsx_vhsubw_q_d`: signed widening half-subtract intrinsics.
- `__lsx_vpickve2gr_wu`: incidental extractor used once; it is not the focus of the test.
- `__m128i`: primary vector type for operands and expected values.
- `ASSERTEQ_64(__LINE__, expected, actual)`: per-case checker.

## Control flow
The program is structured as a flat series of cases. Each case writes two operand vectors, computes one intrinsic call, and asserts exact equality to a hand-encoded expected vector. The progression moves through progressively wider signed subtraction forms and includes zeros, all-ones, sign-extreme values, and mixed patterns to detect bad lane widening or reversed operand order.

## Dependencies
- `../simd_correctness_check.h` for the equality assertion.
- `<lsxintrin.h>` for the LSX intrinsic declarations.
- DejaGNU options `-mlsx -w -fno-strict-aliasing`.

## Integration points
This is the signed subtraction counterpart to the signed `vhaddw` test and part of the same LoongArch LSX arithmetic cluster. A failure here would point to GCC backend issues in widening-subtract builtin expansion, sign handling, or lane ordering.

## Risks
- Because expected results are hard-coded, accidental copy or transcription mistakes are difficult to distinguish from backend bugs without manual recalculation.
- The one `vpickve2gr_wu` call is effectively noise for the main intent and could distract a reader auditing only `vhsubw` behavior.
- The file does not isolate each width transition into helper functions, so debugging relies on line numbers rather than named subtests.

## Test/build signals
- Runtime success requires all assertions to pass.
- Build success requires LSX intrinsic support and tolerance for the aliasing-based test setup.
- The file gives coverage across all signed widening-subtract widths, which is a strong backend regression signal even though the cases are sample-based.
