# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/st1_bf16_x2.c

## Purpose
This source is a GCC AArch64 SVE/SVE2 ACLE assembly test for `st1_bf16_x2`. It uses named macro-generated functions and inline assembly regex comments to verify that the ACLE intrinsics in this file lower to the expected instructions and operand arrangements. This file is a store-addressing regression test rather than a pure arithmetic lowering check. The file contains streaming-compatibility gating for SME2-enabled variants.

## Important APIs and Data Structures
Visible harness dependency: #include "test_sve_acle.h". Test macros used in this file: TEST_STORE_COUNT. SVE data types visible in the source: svbfloat16x2_t. Intrinsic spellings exercised here include svcnth, sve2p1, svst1, svst1_bf16_x2, svst1_vnum, svst1_vnum_bf16_x2. Assembly mnemonics referenced by the expectations include st1h, ret, incb, decb, addvl, mov, cntb, madd, ....

## Control Flow
The file is declarative and linear: each expectation comment block is followed by a single `TEST_*` macro invocation that emits one checkable function. There are 26 generated entry points in total; representative names are st1_bf16_base, st1_bf16_index, st1_bf16_1, st1_bf16_2, .... The variants are organized around operand relationships and encoding edges such as tied versus untied registers, predication forms, scalar-immediate forms, and boundary immediates as applicable to this source.

## Dependencies
The only direct code dependency visible in the source is `test_sve_acle.h`, which supplies the test macros, type aliases, and check harness expected by these files. Build-time behavior is also conditioned by DejaGnu directives and, when present, file-local target pragmas. #pragma GCC target "+sve2p1"; #pragma GCC target "+sme2"

## Integration Points
This file sits at the boundary between the ACLE front end and the AArch64 backend: the intrinsic spelling must map to the correct GCC builtin, the builtin must preserve the intended operand ties/predication form, and final code generation must match the assembly regex baked into the test comments. For store-count tests, the integration point also includes address-folding and vector-length scaled offset formation. For narrowing or dual-type tests, the integration point includes lane-width selection and signedness handling.

## Risks
The checks are regex-based `check-function-bodies` expectations, so small instruction-selection or register-allocation changes can break the test even when semantics stay correct. Operand-shaping coverage depends on patterns such as tied/untied variants and predication modes (_x); those are the most likely places for backend regressions to surface. Immediate boundary coverage is intentional here: #2, #14, #16, #-2, #-16, #-18. Changes to range handling or constant materialization could invalidate expectations. Target-feature gating is part of the file contract, so toolchain configuration and multilib differences can change whether the source assembles, only compiles, or is skipped.

## Test/Build Signals
DejaGnu directives: /* { dg-do assemble { target aarch64_asm_sve2p1_ok } } */; /* { dg-do compile { target { ! aarch64_asm_sve2p1_ok } } } */; /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } } */ Local target configuration: #pragma GCC target "+sve2p1"; #pragma GCC target "+sme2" Macro-generated test entry points: 26 total; examples: st1_bf16_base, st1_bf16_index, st1_bf16_1, st1_bf16_2, ... Expected instruction vocabulary observed in comments: st1h, ret, incb, decb, addvl, mov, cntb, madd, ... Immediate values exercised in the expected assembly include #2, #14, #16, #-2, #-16, #-18.
