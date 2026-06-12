# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/sudot_lane_za32_s8_vg1x2.c

## Purpose
This file validates the lane-based SME2 dot-product accumulate intrinsic for `svint8x2_t` operands accumulating into 32-bit ZA rows. Its purpose is to ensure the typed and overloaded `svsudot_lane_za32_*` entry points lower to `sudot` with the expected lane index, row selector, and tuple width.

## Important APIs/Data Structures
- Macro harness: `TEST_ZA_LANE`, `TEST_ZA_LANE_Z15`.
- Core intrinsics: `svsudot_lane_za32_s8_vg1x2`, `svsudot_lane_za32_vg1x2`.
- Data structures: `svint8x2_t`, `svuint8_t`.
- The lane operand is part of the API contract; this file explicitly covers byte lanes `0` through `3`.

## Control Flow
The wrappers start with immediate-zero and incoming-register row selectors, then cover direct row selection, `+7`, `+8`, and `-1` arithmetic rewrites. Across `10 cases the file walks lane indices `0..3`, low and high tuple starts, a `z15` preservation case, and a `z16` move-to-low-register case. The last two cases deliberately probe awkward tuple starts (`z17`/`z22` or their x4 equivalents) so the test can observe how GCC and the assembler cooperate on register-group legality.

## Dependencies
The source depends on `test_sme2_acle.h` for intrinsic declarations and the `TEST_ZA_LANE` macro family. There are no extra feature pragmas in this file, so all gating is implicit in the target that runs the AArch64 SME2 testsuite.

## Integration Points
This file exercises the path where ACLE lane operands become explicit lane selectors in AArch64 SME2 assembly. That makes it useful for catching regressions in tuple-width tracking, row-selector lowering, and preservation of small lane immediates through instruction selection.

## Risks
The major risk points are lane-index mapping and scratch-register choices around `z15` and `z16`. Because some regexes intentionally allow move sequences rather than fixed registers, a backend cleanup can still trip the matcher if it stops fitting the accepted shape.

## Test/Build Signals
Validation is compile-time only through `check-function-bodies`. A pass indicates that the compiler still emits the expected `sudot za.s[...]` lane form for each selector/lane/register-group combination; there is no runtime numeric verification.
