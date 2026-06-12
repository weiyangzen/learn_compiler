# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/add_u16_x2.c

## Purpose
This file is an SME2 ACLE assembly-lowering test for tuple add on unsigned 16-bit elements with an x2 tuple grouping. It uses macro-generated cases to prove the specialized `svadd_single_*` builtin and the generic `svadd` spelling both collapse to the expected tuple `add` instruction with only the register moves needed for awkward operand placement.

## Important APIs/Data Structures
- Macro harness: `TEST_XN_SINGLE, TEST_XN_SINGLE_AWKWARD, TEST_XN_SINGLE_Z15` with 9 named cases such as `add_z24_z24_z0, add_z24_z28_z0, add_z24_z1_z0, add_z1_z24_z0, add_z1_z1_z0, add_z18_z18_z0, and 3 more`.
- Tuple/vector types: `svuint16x2_t, svuint16_t`.
- Key intrinsics: `svadd_single_u16_x2, svadd`.

## Control Flow
There is no runtime algorithm. Each macro expands to a tiny leaf function covering one register-allocation scenario: tied operands, copied sources, result copy-back, awkward allocation pressure, `z15` handling, or high-register scalar inputs. `check-function-bodies` then matches each emitted function body against a hand-written asm regex block.

## Dependencies
- Depends on `test_sme2_acle.h` for the `TEST_*` macro scaffolding and helper declarations.
- The only explicit harness directive is `dg-final { check-function-bodies ... -DCHECK_ASM }`.

## Integration Points
Integration points are the ACLE builtin mapper, tuple register-group handling, reload/register allocation, and final AArch64 SME2 assembly printing.

## Risks
These tests are intentionally code-shape centric. They do not execute the arithmetic, and the regex blocks can fail on benign register-allocation changes even when the generated code remains correct.

## Test/Build Signals
- Includes: `test_sme2_acle.h`.
- Macro harnesses used: `TEST_XN_SINGLE, TEST_XN_SINGLE_AWKWARD, TEST_XN_SINGLE_Z15` across 9 named cases.
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Representative matched asm mnemonics: `add, ret, mov`.
