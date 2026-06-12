# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/bfmlslt_lane_f32.c

## Purpose
This file checks SME2 ACLE lowering for `bfmlslt`/`bfmlslt`-style bfloat16 multiply-subtract-long operations on f32 accumulators including explicit lane selection. The cases focus on tied vs untied destinations and scalar/lane operand materialization, which are common sources of extra `movprfx` or register-copy mistakes.

## Important APIs/Data Structures
- Macro harness: `TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_DUAL_LANE_REG` with 8 named cases such as `bfmlslt_lane_0_f32_tied1, bfmlslt_lane_0_f32_tied2, bfmlslt_lane_0_f32_tied3, bfmlslt_lane_0_f32_untied, bfmlslt_lane_1_f32, bfmlslt_lane_7_f32, and 2 more`.
- Key intrinsics: `svbfmlslt_lane_f32, svbfmlslt_lane`.
- Main types: `svfloat32_t, svbfloat16_t`.

## Control Flow
Each macro expansion creates a single leaf function. The test matrix covers fully tied destinations, destination reversal cases that require `movprfx`, untied source/destination cases, and scalar or lane-specific forms where one operand is supplied through `h7` or an indexed lane. The expected asm blocks spell out exactly when a move prefix should or should not appear.

## Dependencies
- Depends on `test_sme2_acle.h` for `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, and `TEST_DUAL_ZD`.
- Uses only `check-function-bodies` for validation.

## Integration Points
This integrates ACLE overloaded builtin resolution, lane operand lowering, and the backend's `movprfx`/instruction selection logic for BF16-to-F32 fused operations.

## Risks
Because the test is written around exact `movprfx` patterns, it is intentionally brittle with respect to code-quality changes. It also does not check numerical rounding behavior, only structural lowering.

## Test/Build Signals
- Includes: `test_sme2_acle.h`.
- Macro harnesses used: `TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_DUAL_LANE_REG` across 8 named cases.
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Representative matched asm mnemonics: `bfmlslt, ret, mov, movprfx, str, ldr`.
