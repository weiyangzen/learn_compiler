# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ptrue_c32.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svptrue_c32`, verifying that GCC lowers the ACLE intrinsic family to `ptrue, mov, ret` assembly patterns, under SVE2.1-only target gating.

## Important APIs/Data Structures
- Intrinsics exercised: `svptrue_c32`.
- Harness macros: `TEST_PN`.
- Expected instruction mnemonics: `ptrue, mov, ret`.
- Named assembly-check cases: `ptrue_pn0, ptrue_pn7, ptrue_pn8, ptrue_pn15`.

## Control Flow
- The file defines 4 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.
- Uses target pragmas `"+sve2p1"; "+sme2"` to force the required architectural feature set inside the translation unit.
- The optional `STREAMING_COMPATIBLE` branch adds SME2 coverage, so the test also acts as a guard against streaming-mode codegen regressions.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svptrue_c32`) against overloaded aliases (``) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `ptrue, mov, ret`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.
- Feature gating is part of the contract: running without SVE2.1 support should stop at compile coverage instead of reaching unsupported assembly matching.

## Test/Build Signals
- Build signal: the file forces `"+sve2p1"; "+sme2"` before any test case definitions.
- Coverage signal: 4 named case(s) are present (`ptrue_pn0` ... `ptrue_pn15`).
- Assembly signal: regex comments expect `ptrue, mov, ret` in the final output.
