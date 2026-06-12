# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/rshl_u64_x4.c

## Purpose
This file is a GCC AArch64 SME2 ACLE assembly test for rounded shift-left/right op. It defines 16 focused test cases that call svrshl, svrshl_single_u64_x4, svrshl_u64_x4 and then checks that compilation lowers them to the expected mov, urshl patterns over 4-vector tuple forms, scalar-shift single-lane forms using 64-bit elements.

## Important APIs/Data Structures
- ACLE intrinsics under test: svrshl, svrshl_single_u64_x4, svrshl_u64_x4.
- Test harness macros used: TEST_DUAL_XN, TEST_XN_SINGLE, TEST_XN_SINGLE_AWKWARD, TEST_XN_SINGLE_Z15; these macros synthesize wrapper functions whose bodies are matched by `check-function-bodies` comments.
- Key expected instructions: mov, urshl; surrounding `mov`, `add`, or `sub` setup is part of the acceptance criteria when present.
- Data-structure focus: tuple vector types plus single-lane companion vectors, used to verify both full-tuple and scalar-lane operand forms.

## Control Flow
- Each `TEST_*` macro expands to a tiny wrapper that evaluates one intrinsic call and immediately returns the result; there is no runtime branching beyond whatever address or register shuffling the compiler introduces.
- The file covers both tuple-by-tuple shifts and single-lane shift controls; the awkward cases validate that legalization moves preserve the final `srshl` or `urshl` opcode.
- Representative wrapper labels in this file include rshl_z0_z0_z4, rshl_z4_z4_z0, rshl_z18_z18_z4, rshl_z23_z23_z28.

## Dependencies
- Local dependency: `test_sme2_acle.h`, which supplies the `TEST_*` macro definitions and the ACLE type aliases referenced in each wrapper.
- Target feature dependency is carried by the testsuite driver and the intrinsic selection itself rather than a local pragma in this file.
- DejaGnu dependency: `dg-final { check-function-bodies ... }` drives regex matching against generated assembly.

## Integration Points
- Front-end integration: the C parser and AArch64 ACLE builtin mapping must recognize every intrinsic in this file and assign the correct tuple or vector type.
- Middle-end/back-end integration: register allocation and AArch64 SME2 instruction selection must preserve tuple grouping, tile indices, and predicate/register constraints while still producing the regex-matched instruction sequence.
- Tuple/single-lane integration point: scalar control operands must be accepted from ordinary Z registers and, when necessary, copied into encodable registers without changing semantics.

## Risks
- These tests are regex-based assembly checks, so they can miss semantic problems that still happen to print the same mnemonic sequence, and they can also fail on benign scheduler or register-allocation changes if the regexes are too tight.
- Signed and unsigned variants are easy to confuse; using `srshl` where `urshl` is required, or mishandling single-lane control operands, would break the intended coverage.
- Awkward destination register cases depend on register shuffles remaining legal; backend changes around tuple move legalization are likely to surface here first.

## Test/Build Signals
- Primary signal: `check-function-bodies` validates 16 wrapper functions against regexes that require mov, urshl.
- Build mode signal: the file relies on default compilation plus the final assembly-body matcher.
- Coverage signal: both direct tuple operands and single-lane control variants are exercised, along with awkward register groups that force legalization moves.
