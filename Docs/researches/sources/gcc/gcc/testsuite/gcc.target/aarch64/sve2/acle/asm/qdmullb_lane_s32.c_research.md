# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qdmullb_lane_s32.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqdmullb_lane_s32`, verifying that GCC lowers the ACLE intrinsic family to `sqdmullb, ret, str, mov` assembly patterns, for `svint32_t, svint16_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqdmullb_lane_s32, svqdmullb_lane`.
- Types and tuple/predicate shapes: `svint32_t, svint16_t`.
- Harness macros: `TEST_TYPE_CHANGE_Z, TEST_DUAL_LANE_REG`.
- Expected instruction mnemonics: `sqdmullb, ret, str, mov, ldr`.
- Named assembly-check cases: `qdmullb_lane_0_s32_tied1, qdmullb_lane_0_s32_tied2, qdmullb_lane_0_s32_untied, qdmullb_lane_1_s32, qdmullb_lane_2_s32, qdmullb_lane_3_s32, qdmullb_lane_4_s32, qdmullb_lane_5_s32` and 4 more.

## Control Flow
- The file defines 12 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqdmullb_lane_s32, svqdmullb_lane`) against overloaded aliases (``) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqdmullb, ret, str, mov, ldr`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.

## Test/Build Signals
- Coverage signal: 12 named case(s) are present (`qdmullb_lane_0_s32_tied1` ... `qdmullb_lane_z16_s32`).
- Assembly signal: regex comments expect `sqdmullb, ret, str, mov, ldr` in the final output.
