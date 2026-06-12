# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qdmlalbt_s32.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqdmlalbt_s32`, verifying that GCC lowers the ACLE intrinsic family to `sqdmlalbt, ret, mov, movprfx` assembly patterns, for `svint32_t, svint16_t, int16_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqdmlalbt_s32, svqdmlalbt, svqdmlalbt_n_s32`.
- Types and tuple/predicate shapes: `svint32_t, svint16_t, int16_t`.
- Harness macros: `TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_DUAL_ZX`.
- Expected instruction mnemonics: `sqdmlalbt, ret, mov, movprfx`.
- Named assembly-check cases: `qdmlalbt_s32_tied1, qdmlalbt_s32_tied2, qdmlalbt_s32_tied3, qdmlalbt_s32_untied, qdmlalbt_w0_s32_tied1, qdmlalbt_w0_s32_untied, qdmlalbt_11_s32_tied1, qdmlalbt_11_s32_untied`.

## Control Flow
- The file defines 8 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Scalar/immediate forms check the compiler's scalar-to-vector materialization path before the main instruction is issued.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqdmlalbt_s32, svqdmlalbt_n_s32`) against overloaded aliases (`svqdmlalbt`) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqdmlalbt, ret, mov, movprfx`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.

## Test/Build Signals
- Coverage signal: 8 named case(s) are present (`qdmlalbt_s32_tied1` ... `qdmlalbt_11_s32_untied`).
- Assembly signal: regex comments expect `sqdmlalbt, ret, mov, movprfx` in the final output.
