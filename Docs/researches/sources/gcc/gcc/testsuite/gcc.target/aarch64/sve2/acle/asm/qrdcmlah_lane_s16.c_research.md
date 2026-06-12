# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qrdcmlah_lane_s16.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqrdcmlah_lane_s16`, verifying that GCC lowers the ACLE intrinsic family to `sqrdcmlah, ret, mov, movprfx` assembly patterns, for `svint16_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqrdcmlah_lane_s16, svqrdcmlah_lane`.
- Types and tuple/predicate shapes: `svint16_t`.
- Harness macros: `TEST_UNIFORM_Z, TEST_DUAL_LANE_REG`.
- Expected instruction mnemonics: `sqrdcmlah, ret, mov, movprfx, str, ldr`.
- Named assembly-check cases: `qrdcmlah_lane_0_0_s16_tied1, qrdcmlah_lane_0_0_s16_tied2, qrdcmlah_lane_0_0_s16_tied3, qrdcmlah_lane_0_0_s16_untied, qrdcmlah_lane_0_90_s16_tied1, qrdcmlah_lane_0_90_s16_tied2, qrdcmlah_lane_0_90_s16_tied3, qrdcmlah_lane_0_90_s16_untied` and 13 more.

## Control Flow
- The file defines 21 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqrdcmlah_lane_s16, svqrdcmlah_lane`) against overloaded aliases (``) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqrdcmlah, ret, mov, movprfx, str, ldr`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.

## Test/Build Signals
- Coverage signal: 21 named case(s) are present (`qrdcmlah_lane_0_0_s16_tied1` ... `qrdcmlah_lane_z16_s16`).
- Assembly signal: regex comments expect `sqrdcmlah, ret, mov, movprfx, str, ldr` in the final output.
