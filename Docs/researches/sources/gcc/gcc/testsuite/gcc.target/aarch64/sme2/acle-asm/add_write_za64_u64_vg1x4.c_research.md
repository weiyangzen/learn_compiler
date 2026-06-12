# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/add_write_za64_u64_vg1x4.c

## Purpose
This file checks SME2 ACLE lowering for ZA write-add forms targeting `za.d` slices with unsigned 64-bit source elements in `vg1x4` groups. It verifies both tuple-plus-tuple and tuple-plus-single-vector forms, including row-index arithmetic and awkward register placements.

## Important APIs/Data Structures
- Macro harness: `TEST_ZA_XN, TEST_ZA_SINGLE, TEST_ZA_SINGLE_Z15` with 17 named functions such as `add_write_0_z0_z0, add_write_w0_z0_z0, add_write_w8_z0_z4, add_write_w8_z0_z18, add_write_w8_z18_z28, add_write_w8_z28_z23, and 11 more`.
- Key intrinsics: `svadd_write_za64_u64_vg1x4, svadd_write_za64_vg1x4, svadd_write_single_za64_u64_vg1x4`.
- Representative asm mnemonic: `mov, add, ret, sub, and 2 more` on ZA slices.

## Control Flow
The file is a catalog of tiny macro-expanded functions. Early cases vary the ZA row selector (`0`, `w0`, `w8 + 7`, `w8 - 1`, and similar expressions); middle cases stress aligned vs misaligned tuple registers; later cases switch to the `_single_` forms that consume one tuple plus one vector register. The harness checks each case independently with `check-function-bodies`.

## Dependencies
- Depends on `test_sme2_acle.h` for `TEST_ZA_XN`, `TEST_ZA_SINGLE`, and related helpers.
- There are no extra headers or target pragmas in the file itself beyond what the harness provides.

## Integration Points
This integrates ACLE builtin lowering for ZA write forms, immediate/index expression folding, tuple register grouping, and backend asm emission for ZA slice operands.

## Risks
The regexes focus on canonical register sequences and may break on harmless reallocation differences. The tests also validate lowering shape only, not the numeric accumulation semantics of ZA at runtime.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+sme-i16i64"`.
- Includes: `test_sme2_acle.h`.
- Macro harnesses used: `TEST_ZA_XN, TEST_ZA_SINGLE, TEST_ZA_SINGLE_Z15` across 17 named cases.
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Representative matched asm mnemonics: `mov, add, ret, sub, str, ldr`.
