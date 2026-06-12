# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qdmulh_lane_s64.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqdmulh_lane_s64`, verifying that GCC lowers the ACLE intrinsic family to `sqdmulh, ret, str, ldr` assembly patterns, for `svint64_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqdmulh_lane_s64, svqdmulh_lane`.
- Types and tuple/predicate shapes: `svint64_t`.
- Harness macros: `TEST_UNIFORM_Z, TEST_DUAL_LANE_REG`.
- Expected instruction mnemonics: `sqdmulh, ret, str, ldr, mov`.
- Named assembly-check cases: `qdmulh_lane_0_s64_tied1, qdmulh_lane_0_s64_tied2, qdmulh_lane_0_s64_untied, qdmulh_lane_1_s64, qdmulh_lane_z15_s64, qdmulh_lane_z16_s64`.

## Control Flow
- The file defines 6 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqdmulh_lane_s64, svqdmulh_lane`) against overloaded aliases (``) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqdmulh, ret, str, ldr, mov`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.

## Test/Build Signals
- Coverage signal: 6 named case(s) are present (`qdmulh_lane_0_s64_tied1` ... `qdmulh_lane_z16_s64`).
- Assembly signal: regex comments expect `sqdmulh, ret, str, ldr, mov` in the final output.
