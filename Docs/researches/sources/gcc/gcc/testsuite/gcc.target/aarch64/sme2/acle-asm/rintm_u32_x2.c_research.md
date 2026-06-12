# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/rintm_u32_x2.c

## Purpose
This file is a GCC AArch64 SME2 ACLE assembly test for round-toward-minus-infinity floating-point op. It defines 6 focused test cases that call svrintm, svrintm_f32_x2 and then checks that compilation lowers them to the expected frintm, mov patterns over 2-vector tuple forms using 32-bit elements.

## Important APIs/Data Structures
- ACLE intrinsics under test: svrintm, svrintm_f32_x2.
- Test harness macros used: TEST_XN; these macros synthesize wrapper functions whose bodies are matched by `check-function-bodies` comments.
- Key expected instructions: frintm, mov; surrounding `mov`, `add`, or `sub` setup is part of the acceptance criteria when present.
- Data-structure focus: tuple vector types whose register grouping matters, even though the wrappers themselves are emitted through the generic `TEST_XN` harness.

## Control Flow
- Each `TEST_*` macro expands to a tiny wrapper that evaluates one intrinsic call and immediately returns the result; there is no runtime branching beyond whatever address or register shuffling the compiler introduces.
- The wrappers sweep clean register-group cases and awkward source/destination overlaps so the expected `frint*` opcode remains stable even when tuple moves are needed around it.
- Representative wrapper labels in this file include rintm_z0_z0, rintm_z0_z4, rintm_z4_z18, rintm_z18_z23.

## Dependencies
- Local dependency: `test_sme2_acle.h`, which supplies the `TEST_*` macro definitions and the ACLE type aliases referenced in each wrapper.
- Target feature dependency is carried by the testsuite driver and the intrinsic selection itself rather than a local pragma in this file.
- DejaGnu dependency: `dg-final { check-function-bodies ... }` drives regex matching against generated assembly.

## Integration Points
- Front-end integration: the C parser and AArch64 ACLE builtin mapping must recognize every intrinsic in this file and assign the correct tuple or vector type.
- Middle-end/back-end integration: register allocation and AArch64 SME2 instruction selection must preserve tuple grouping, tile indices, and predicate/register constraints while still producing the regex-matched instruction sequence.

## Risks
- These tests are regex-based assembly checks, so they can miss semantic problems that still happen to print the same mnemonic sequence, and they can also fail on benign scheduler or register-allocation changes if the regexes are too tight.
- A backend that rewrites tuple moves incorrectly could still emit the right `frint*` mnemonic but corrupt source or destination grouping around awkward register cases.
- Awkward destination register cases depend on register shuffles remaining legal; backend changes around tuple move legalization are likely to surface here first.

## Test/Build Signals
- Primary signal: `check-function-bodies` validates 6 wrapper functions against regexes that require frintm, mov.
- Build mode signal: the file relies on default compilation plus the final assembly-body matcher.
- Coverage signal: the wrappers span easy and awkward register-group combinations so opcode selection and move insertion are checked together.
