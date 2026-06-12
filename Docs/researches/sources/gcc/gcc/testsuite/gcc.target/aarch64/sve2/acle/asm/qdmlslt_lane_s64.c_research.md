# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qdmlslt_lane_s64.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqdmlslt_lane_s64`, verifying that GCC lowers the ACLE intrinsic family to `sqdmlslt, ret, mov, movprfx` assembly patterns, for `svint64_t, svint32_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqdmlslt_lane_s64, svqdmlslt_lane`.
- Types and tuple/predicate shapes: `svint64_t, svint32_t`.
- Harness macros: `TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_DUAL_LANE_REG`.
- Expected instruction mnemonics: `sqdmlslt, ret, mov, movprfx, str, ldr`.
- Named assembly-check cases: `qdmlslt_lane_0_s64_tied1, qdmlslt_lane_0_s64_tied2, qdmlslt_lane_0_s64_tied3, qdmlslt_lane_0_s64_untied, qdmlslt_lane_z15_s64, qdmlslt_lane_z16_s64`.

## Control Flow
- The file defines 6 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqdmlslt_lane_s64, svqdmlslt_lane`) against overloaded aliases (``) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqdmlslt, ret, mov, movprfx, str, ldr`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.

## Test/Build Signals
- Coverage signal: 6 named case(s) are present (`qdmlslt_lane_0_s64_tied1` ... `qdmlslt_lane_z16_s64`).
- Assembly signal: regex comments expect `sqdmlslt, ret, mov, movprfx, str, ldr` in the final output.
