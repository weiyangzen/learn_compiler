# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qadd_s64.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqadd_s64`, verifying that GCC lowers the ACLE intrinsic family to `sqadd, ret, mov, movprfx` assembly patterns, for `svint64_t, int64_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqadd_s64, svqadd, svqadd_n_s64, svqadd_s64_m, svqadd_m, svqadd_n_s64_m, svqadd_s64_z, svqadd_z, svqadd_n_s64_z, svqadd_s64_x, svqadd_x, svqadd_n_s64_x`.
- Types and tuple/predicate shapes: `svint64_t, int64_t`.
- Harness macros: `TEST_UNIFORM_Z, TEST_UNIFORM_ZX`.
- Expected instruction mnemonics: `sqadd, ret, mov, movprfx, sqsub, (, |, )`.
- Named assembly-check cases: `qadd_s64_tied1, qadd_s64_tied2, qadd_s64_untied, qadd_x0_s64_tied1, qadd_x0_s64_untied, qadd_1_s64_tied1, qadd_1_s64_untied, qadd_127_s64` and 44 more.

## Control Flow
- The file defines 52 macro-driven test case(s) after the directive/header preamble.
- Cases are partitioned by predication mode (`_m`, `_z`, `_x`) so the expected `movprfx` and merge/zeroing behavior is visible in the emitted assembly.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Scalar/immediate forms check the compiler's scalar-to-vector materialization path before the main instruction is issued.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqadd_s64, svqadd_n_s64, svqadd_s64_m, svqadd_m`) against overloaded aliases (`svqadd`) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqadd, ret, mov, movprfx, sqsub, (`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.
- Predicated forms rely on correct `movprfx` fusion rules; regressions can still compile but silently alter merge/zero semantics or pessimize code shape.

## Test/Build Signals
- Coverage signal: 52 named case(s) are present (`qadd_s64_tied1` ... `qadd_m128_s64_x`).
- Assembly signal: regex comments expect `sqadd, ret, mov, movprfx, sqsub, (, |, )` in the final output.
