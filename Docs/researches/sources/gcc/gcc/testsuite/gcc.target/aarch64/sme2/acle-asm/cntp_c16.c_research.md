# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/cntp_c16.c

## Purpose
This file tests SME2 ACLE lowering for the count-predicate instruction on PN registers. It verifies that different predicate registers and different `vlx2`/`vlx4` multipliers reach a single `cntp` instruction with the expected destination GPR and element width.

## Important APIs/Data Structures
- Macro harness: `TEST_COUNT_PN` with case functions `cntp_x0_pn0_2, cntp_x15_pn7_4, cntp_x17_pn8_2, cntp_x0_pn15_4`.
- Key intrinsic family: `svcntp_c16`.
- The file has `4` explicit PN/register-width combinations.

## Control Flow
Each macro expansion is a one-instruction leaf wrapper. The cases vary destination general-purpose register (`x0`, `x15`, `x17`) and predicate register (`pn0`, `pn7`, `pn8`, `pn15`) while toggling the vector-length multiplier between 2 and 4.

## Dependencies
- Depends on `test_sme2_acle.h` for `TEST_COUNT_PN`.
- Validation is entirely through `check-function-bodies` and inline asm regex comments.

## Integration Points
Integration is with the ACLE predicate-count builtin and the backend's encoding of PN-register and VL-multiplier operands.

## Risks
The file is a narrow encoding test and does not execute any predicate logic. It also assumes the emitted function remains a minimal leaf wrapper.

## Test/Build Signals
- Includes: `test_sme2_acle.h`.
- Macro harnesses used: `TEST_COUNT_PN` across 4 named cases.
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Representative matched asm mnemonics: `cntp, ret`.
