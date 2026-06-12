# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qneg_s32.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqneg_s32_m`, verifying that GCC lowers the ACLE intrinsic family to `sqneg, ret, mov, movprfx` assembly patterns, for `svint32_t` data shapes, under SVE2 target assumptions.

## Important APIs/Data Structures
- Intrinsics exercised: `svqneg_s32_m, svqneg_m, svqneg_s32_z, svqneg_z, svqneg_s32_x, svqneg_x`.
- Types and tuple/predicate shapes: `svint32_t`.
- Harness macros: `TEST_UNIFORM_Z`.
- Expected instruction mnemonics: `sqneg, ret, mov, movprfx`.
- Named assembly-check cases: `qneg_s32_m_tied12, qneg_s32_m_tied1, qneg_s32_m_tied2, qneg_s32_m_untied, qneg_s32_z_tied1, qneg_s32_z_untied, qneg_s32_x_tied1, qneg_s32_x_untied`.

## Control Flow
- The file defines 8 macro-driven test case(s) after the directive/header preamble.
- Cases are partitioned by predication mode (`_m`, `_z`, `_x`) so the expected `movprfx` and merge/zeroing behavior is visible in the emitted assembly.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- Tied and untied destination/source arrangements are covered explicitly to validate copy elision versus inserted `mov`/`movprfx` sequences.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqneg_s32_m, svqneg_m, svqneg_s32_z, svqneg_z`) against overloaded aliases (``) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqneg, ret, mov, movprfx`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.
- Predicated forms rely on correct `movprfx` fusion rules; regressions can still compile but silently alter merge/zero semantics or pessimize code shape.

## Test/Build Signals
- Coverage signal: 8 named case(s) are present (`qneg_s32_m_tied12` ... `qneg_s32_x_untied`).
- Assembly signal: regex comments expect `sqneg, ret, mov, movprfx` in the final output.
