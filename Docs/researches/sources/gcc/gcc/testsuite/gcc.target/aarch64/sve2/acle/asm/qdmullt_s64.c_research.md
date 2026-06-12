# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qdmullt_s64.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqdmullt_s64`, verifying that GCC lowers the ACLE intrinsic family to `sqdmullt, ret, mov` assembly patterns, for `svint64_t, svint32_t, int32_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqdmullt_s64, svqdmullt, svqdmullt_n_s64`.
- Types and tuple/predicate shapes: `svint64_t, svint32_t, int32_t`.
- Harness macros: `TEST_TYPE_CHANGE_Z, TEST_TYPE_CHANGE_ZX`.
- Expected instruction mnemonics: `sqdmullt, ret, mov`.
- Named assembly-check cases: `qdmullt_s64_tied1, qdmullt_s64_tied2, qdmullt_s64_untied, qdmullt_w0_s64_tied1, qdmullt_w0_s64_untied, qdmullt_11_s64_tied1, qdmullt_11_s64_untied`.

## Control Flow
- The file defines 7 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Scalar/immediate forms check the compiler's scalar-to-vector materialization path before the main instruction is issued.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqdmullt_s64, svqdmullt_n_s64`) against overloaded aliases (`svqdmullt`) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqdmullt, ret, mov`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.

## Test/Build Signals
- Coverage signal: 7 named case(s) are present (`qdmullt_s64_tied1` ... `qdmullt_11_s64_untied`).
- Assembly signal: regex comments expect `sqdmullt, ret, mov` in the final output.
