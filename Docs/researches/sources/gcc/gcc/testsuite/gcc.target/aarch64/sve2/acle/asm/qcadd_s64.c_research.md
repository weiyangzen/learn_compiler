# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qcadd_s64.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqcadd_s64`, verifying that GCC lowers the ACLE intrinsic family to `sqcadd, ret, mov, movprfx` assembly patterns, for `svint64_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqcadd_s64, svqcadd`.
- Types and tuple/predicate shapes: `svint64_t`.
- Harness macros: `TEST_UNIFORM_Z`.
- Expected instruction mnemonics: `sqcadd, ret, mov, movprfx`.
- Named assembly-check cases: `qcadd_90_s64_tied1, qcadd_90_s64_tied2, qcadd_90_s64_untied, qcadd_270_s64_tied1, qcadd_270_s64_tied2, qcadd_270_s64_untied`.

## Control Flow
- The file defines 6 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqcadd_s64`) against overloaded aliases (`svqcadd`) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqcadd, ret, mov, movprfx`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.

## Test/Build Signals
- Coverage signal: 6 named case(s) are present (`qcadd_90_s64_tied1` ... `qcadd_270_s64_untied`).
- Assembly signal: regex comments expect `sqcadd, ret, mov, movprfx` in the final output.
