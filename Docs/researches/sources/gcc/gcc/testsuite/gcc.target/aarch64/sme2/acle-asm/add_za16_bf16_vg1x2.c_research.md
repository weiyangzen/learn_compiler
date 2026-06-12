# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/add_za16_bf16_vg1x2.c

## Purpose
This file tests SME2 ACLE lowering for in-place ZA slice accumulation via `add` on `za.h` elements using `bf16` source tuples in `vg1x2` layout. The goal is to confirm the row-selector expression and tuple register group are preserved cleanly in the final ZA `add` instruction.

## Important APIs/Data Structures
- Macro harness: `TEST_ZA_XN` with 12 named cases such as `add_0_z0, add_w0_z0, add_w7_z0, add_w8_z0, add_w11_z0, add_w12_z0, and 6 more`.
- Key intrinsics: `svadd_za16_bf16_vg1x2, svadd_za16_vg1x2`.
- The main data carriers are `svbfloat16x2_t`.

## Control Flow
Each macro expansion is a leaf function that writes a single ZA slice. The cases vary whether the row index is an immediate, a low register, a high register that must be copied, or an arithmetic expression like `w8 + 8`/`w8 - 1`; they also vary whether the tuple register group is naturally aligned or awkward enough to force extra moves. The asm matcher checks every resulting body.

## Dependencies
- Depends on `test_sme2_acle.h` for the `TEST_ZA_XN` macro family.
- Harness directives present in this file include `/* { dg-do assemble { target aarch64_asm_sme-b16b16_ok } } */, /* { dg-do compile { target { ! aarch64_asm_sme-b16b16_ok } } } */, /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Integration Points
This exercises the builtin interface for ZA accumulator updates, backend handling of row-selector operands, and tuple grouping constraints in the assembler printer.

## Risks
Coverage is precise but narrow: it does not execute the operations and therefore cannot catch functional ZA accumulation bugs that still emit the right shape. Regex matching is also sensitive to allocator refactoring.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+sme-b16b16"`.
- Includes: `test_sme2_acle.h`.
- Macro harnesses used: `TEST_ZA_XN` across 12 named cases.
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Explicit `dg-do` directives are present: `/* { dg-do assemble { target aarch64_asm_sme-b16b16_ok } } */, /* { dg-do compile { target { ! aarch64_asm_sme-b16b16_ok } } } */`.
- Representative matched asm mnemonics: `mov, bfadd, ret, add, sub`.
