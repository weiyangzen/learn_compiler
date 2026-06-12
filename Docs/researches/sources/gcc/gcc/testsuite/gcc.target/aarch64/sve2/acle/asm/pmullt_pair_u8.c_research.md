# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/pmullt_pair_u8.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svpmullt_pair_u8`, verifying that GCC lowers the ACLE intrinsic family to `pmullt, ret, mov` assembly patterns, for `svuint8_t, uint8_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svpmullt_pair_u8, svpmullt_pair, svpmullt_pair_n_u8`.
- Types and tuple/predicate shapes: `svuint8_t, uint8_t`.
- Harness macros: `TEST_UNIFORM_Z, TEST_UNIFORM_ZX`.
- Expected instruction mnemonics: `pmullt, ret, mov`.
- Named assembly-check cases: `pmullt_pair_u8_tied1, pmullt_pair_u8_tied2, pmullt_pair_u8_untied, pmullt_pair_w0_u8_tied1, pmullt_pair_w0_u8_untied, pmullt_pair_11_u8_tied1, pmullt_pair_11_u8_untied`.

## Control Flow
- The file defines 7 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Scalar/immediate forms check the compiler's scalar-to-vector materialization path before the main instruction is issued.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svpmullt_pair_u8, svpmullt_pair, svpmullt_pair_n_u8`) against overloaded aliases (``) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `pmullt, ret, mov`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.

## Test/Build Signals
- Coverage signal: 7 named case(s) are present (`pmullt_pair_u8_tied1` ... `pmullt_pair_11_u8_untied`).
- Assembly signal: regex comments expect `pmullt, ret, mov` in the final output.
