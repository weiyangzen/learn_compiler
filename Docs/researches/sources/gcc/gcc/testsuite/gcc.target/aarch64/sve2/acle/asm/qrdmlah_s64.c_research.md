# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qrdmlah_s64.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqrdmlah_s64`, verifying that GCC lowers the ACLE intrinsic family to `sqrdmlah, ret, mov, movprfx` assembly patterns, for `svint64_t, int64_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqrdmlah_s64, svqrdmlah, svqrdmlah_n_s64`.
- Types and tuple/predicate shapes: `svint64_t, int64_t`.
- Harness macros: `TEST_UNIFORM_Z, TEST_UNIFORM_ZX`.
- Expected instruction mnemonics: `sqrdmlah, ret, mov, movprfx`.
- Named assembly-check cases: `qrdmlah_s64_tied1, qrdmlah_s64_tied2, qrdmlah_s64_tied3, qrdmlah_s64_untied, qrdmlah_x0_s64_tied1, qrdmlah_x0_s64_tied2, qrdmlah_x0_s64_untied, qrdmlah_11_s64_tied1` and 2 more.

## Control Flow
- The file defines 10 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Scalar/immediate forms check the compiler's scalar-to-vector materialization path before the main instruction is issued.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqrdmlah_s64, svqrdmlah_n_s64`) against overloaded aliases (`svqrdmlah`) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqrdmlah, ret, mov, movprfx`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.

## Test/Build Signals
- Coverage signal: 10 named case(s) are present (`qrdmlah_s64_tied1` ... `qrdmlah_11_s64_untied`).
- Assembly signal: regex comments expect `sqrdmlah, ret, mov, movprfx` in the final output.
