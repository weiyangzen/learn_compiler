# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mla_za32_mf8_vg4x2.c

## Purpose
This file is a GCC AArch64 SME2 ACLE code-generation test for full-vector and single-vector overload multiply-accumulate forms in mla_za32_mf8_vg4x2.c. It checks that calls such as svmla_single_za32_mf8_vg4x2_fpm, svmla_za32_mf8_vg4x2_fpm, svmla_za32_vg4x2_fpm lower to the expected fmlall assembly patterns, with the right ZA slice syntax, vector grouping, and register/lane handling for this variant.

## Important APIs/Data Structures
- Test harness macros: TEST_ZA_SINGLE, TEST_ZA_SINGLE_Z15, TEST_ZA_XN.
- ACLE entry points under test: svmla_single_za32_mf8_vg4x2_fpm, svmla_za32_mf8_vg4x2_fpm, svmla_za32_vg4x2_fpm.
- Vector/scalar SME types referenced directly in the file: svmfloat8_t, svmfloat8x2_t.
- Representative generated test symbols: mla_0_z0_z0, mla_w0_z0_z0, mla_w8_z0_z4, mla_w8_z4_z18.

## Control Flow
- Expands to 25 standalone macro-generated test functions with no data-dependent branching.
- Materializes ZA slice selectors through immediate zero, incoming W registers, and named offset expressions taken from the function arguments.
- Covers address arithmetic around the tile selector via explicit add/sub patterns before the final multiply-accumulate instruction.
- Programs fpmr before the emitted instruction, so floating-point mode setup is part of the expected sequence.
- Includes a dedicated z15 case that expects save/restore scaffolding around the core instruction.
- Includes a low-register remap case for z16, proving the compiler can copy an otherwise inconvenient source into an encodable register bank.
- Leaves some misaligned register combinations to the assembler, so the regex deliberately relaxes those cases instead of pinning every register name.
- Switches from grouped-vector forms to svmla_single overloads in the second half of the file to test overloaded scalar-lane RHS lowering.

## Dependencies
- test_sme2_acle.h is the only direct include, so the file relies on that harness for macro expansion, ACLE declarations, and check-function-bodies plumbing.
- #pragma GCC target "+sme+sme-f8f32" constrains code generation to the SME feature subset required by the intrinsic family in this file.
- The dg-do directives split assemble-vs-compile behavior based on feature availability, which is especially important for optional SME floating-point encodings.
- The comment regexes bind the test to AArch64 assembler spellings such as fmlall, making the backend and assembler syntax part of the contract.

## Integration Points
- The file sits at the boundary between ACLE builtin parsing and AArch64 SME2 instruction selection: each svmla call is matched against a specific mnemonic, ZA element width, and vector-group spelling in the comment block.
- It also exercises overloaded intrinsic aliases side-by-side with the type-specific entry points, so name resolution and builtin canonicalization are tested together rather than separately.
- Because some operand alignments are intentionally left for the assembler, this file also checks that GCC forwards borderline-but-legal register groupings instead of normalizing them away too early.

## Risks
- This is a compile-only or assemble-only test, so it can miss semantic bugs that still happen to print the expected mnemonic sequence.
- The regex approach is sensitive to backend scheduling or register-allocation changes; harmless prologue differences can break the test if the pattern is too tight, while loose wildcard patterns can hide real regressions.
- The mf8 variants are additionally exposed to fpmr setup changes, so failures may come from mode-sequencing drift rather than from the multiply-accumulate itself.
- Files that mix grouped and single overloads can mask overload-resolution regressions if only one form changes and the other still matches broadly.

## Test/Build Signals
- Build gating: /* { dg-do assemble { target { aarch64_asm_sme-f8f32_ok } } } */, /* { dg-do compile { target { ! { aarch64_asm_sme-f8f32_ok } } } } */.
- Assembly matching: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */.
- Target feature signal: #pragma GCC target "+sme+sme-f8f32".
- Test density: 25 macro-generated functions; representative names include mla_0_z0_z0, mla_w0_z0_z0, mla_w8_z0_z4, mla_w8_z4_z18.
