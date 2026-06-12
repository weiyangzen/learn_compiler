# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/psel_lane_c16.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svpsel_lane_c16`, verifying that GCC lowers the ACLE intrinsic family to `mov, psel, ret, add` assembly patterns, for `svcount_t` data shapes, under SVE2.1-only target gating.

## Important APIs/Data Structures
- Intrinsics exercised: `svpsel_lane_c16`.
- Types and tuple/predicate shapes: `svcount_t`.
- Harness macros: `TEST_SELECT_P`.
- Expected instruction mnemonics: `mov, psel, ret, add, sub`.
- Named assembly-check cases: `psel_lane_p0_p2_p7_0, psel_lane_p2_p0_p8_w11, psel_lane_p2_p13_p15_w12, psel_lane_p0_p13_p15_w15, psel_lane_p13_p0_p15_w16, psel_lane_p2_p13_p8_w12p1, psel_lane_p13_p0_p7_w12p7, psel_lane_p0_p0_p15_w12p8` and 1 more.

## Control Flow
- The file defines 9 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.
- Uses target pragmas `"+sve2p1"` to force the required architectural feature set inside the translation unit.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svpsel_lane_c16`) against overloaded aliases (``) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `mov, psel, ret, add, sub`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.
- Feature gating is part of the contract: running without SVE2.1 support should stop at compile coverage instead of reaching unsupported assembly matching.

## Test/Build Signals
- Build signal: the file forces `"+sve2p1"` before any test case definitions.
- Coverage signal: 9 named case(s) are present (`psel_lane_p0_p2_p7_0` ... `psel_lane_p13_p13_p7_w12m1`).
- Assembly signal: regex comments expect `mov, psel, ret, add, sub` in the final output.
