# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qrdmlah_lane_s16.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqrdmlah_lane_s16`, verifying that GCC lowers the ACLE intrinsic family to `sqrdmlah, ret, mov, movprfx` assembly patterns, for `svint16_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqrdmlah_lane_s16, svqrdmlah_lane`.
- Types and tuple/predicate shapes: `svint16_t`.
- Harness macros: `TEST_UNIFORM_Z, TEST_DUAL_LANE_REG`.
- Expected instruction mnemonics: `sqrdmlah, ret, mov, movprfx, str, ldr`.
- Named assembly-check cases: `qrdmlah_lane_0_s16_tied1, qrdmlah_lane_0_s16_tied2, qrdmlah_lane_0_s16_tied3, qrdmlah_lane_0_s16_untied, qrdmlah_lane_1_s16, qrdmlah_lane_2_s16, qrdmlah_lane_3_s16, qrdmlah_lane_4_s16` and 5 more.

## Control Flow
- The file defines 13 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqrdmlah_lane_s16, svqrdmlah_lane`) against overloaded aliases (``) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqrdmlah, ret, mov, movprfx, str, ldr`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.

## Test/Build Signals
- Coverage signal: 13 named case(s) are present (`qrdmlah_lane_0_s16_tied1` ... `qrdmlah_lane_z16_s16`).
- Assembly signal: regex comments expect `sqrdmlah, ret, mov, movprfx, str, ldr` in the final output.
