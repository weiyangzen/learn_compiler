# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/amin_f32_x2.c

## Purpose
This file is an SME2 ACLE codegen test for tuple `amin` on f32 data with x2 tuple grouping. It confirms GCC lowers the ACLE builtin to the expected `amin` tuple instruction while handling tied operands, untied operands, and awkward register group placement correctly.

## Important APIs/Data Structures
- Macro harness: `TEST_XN` with 8 case functions such as `amin_z0_z0_z4, amin_z0_z4_z0, amin_z0_z4_z28, amin_z18_z18_z4, amin_z23_z23_z18, amin_z28_z28_z0, and 2 more`.
- Types involved: `svfloat32x2_t`.
- Asm mnemonics captured from comments: `famin, ret, mov`.

## Control Flow
The macro-expanded functions are all leaf wrappers. They systematically vary destination/source overlap and low/high register placement so the backend has to demonstrate the right use of direct tuple ops versus move-assisted setup. `check-function-bodies` validates each function independently.

## Dependencies
- Depends on `test_sme2_acle.h` for `TEST_XN` and related helpers.
- This file also carries `/* { dg-do assemble { target { aarch64_asm_sme2_ok && aarch64_asm_faminmax_ok } } } */, /* { dg-do compile { target { ! { aarch64_asm_sme2_ok && aarch64_asm_faminmax_ok } } } } */, /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */` as its DejaGnu contract.

## Integration Points
Integration is with tuple builtin lowering, reload, and final asm printing for floating-point max/min operations in SME2.

## Risks
The file is shape-based and does not run the arithmetic. It can therefore miss semantic issues that preserve instruction mnemonics, while also being brittle to benign register allocation changes.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+faminmax"`.
- Includes: `test_sme2_acle.h`.
- Macro harnesses used: `TEST_XN` across 8 named cases.
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Explicit `dg-do` directives are present: `/* { dg-do assemble { target { aarch64_asm_sme2_ok && aarch64_asm_faminmax_ok } } } */, /* { dg-do compile { target { ! { aarch64_asm_sme2_ok && aarch64_asm_faminmax_ok } } } } */`.
- Representative matched asm mnemonics: `famin, ret, mov`.
