# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/sra_u32.c

## Purpose
This source is a GCC AArch64 SVE/SVE2 ACLE assembly test for `sra_u32`. It uses named macro-generated functions and inline assembly regex comments to verify that the ACLE intrinsics in this file lower to the expected instructions and operand arrangements. Untied cases are present to make register-copy behavior observable in the final assembly. Tied operand cases are present to check that GCC can reuse the destination register when the intrinsic contract allows it. Expected `movprfx` setup is part of the contract in at least some cases, so the test is sensitive to predication and register allocation details. The source includes explicit scalar-to-vector duplication, which broadens coverage beyond plain register-to-register forms.

## Important APIs and Data Structures
Visible harness dependency: #include "test_sve_acle.h". Test macros used in this file: TEST_UNIFORM_Z. SVE data types visible in the source: svuint32_t. Intrinsic spellings exercised here include svdup_u32, svsra, svsra_n_u32. Assembly mnemonics referenced by the expectations include usra, ret, mov, movprfx, lsr.

## Control Flow
The file is declarative and linear: each expectation comment block is followed by a single `TEST_*` macro invocation that emits one checkable function. There are 10 generated entry points in total; representative names are sra_1_u32_tied1, sra_1_u32_tied2, sra_1_u32_untied, sra_2_u32_tied1, .... The variants are organized around operand relationships and encoding edges such as tied versus untied registers, predication forms, scalar-immediate forms, and boundary immediates as applicable to this source.

## Dependencies
The only direct code dependency visible in the source is `test_sve_acle.h`, which supplies the test macros, type aliases, and check harness expected by these files. Build-time behavior is also conditioned by DejaGnu directives and, when present, file-local target pragmas. No file-local target pragma is present.

## Integration Points
This file sits at the boundary between the ACLE front end and the AArch64 backend: the intrinsic spelling must map to the correct GCC builtin, the builtin must preserve the intended operand ties/predication form, and final code generation must match the assembly regex baked into the test comments. For store-count tests, the integration point also includes address-folding and vector-length scaled offset formation. For narrowing or dual-type tests, the integration point includes lane-width selection and signedness handling.

## Risks
The checks are regex-based `check-function-bodies` expectations, so small instruction-selection or register-allocation changes can break the test even when semantics stay correct. Operand-shaping coverage depends on patterns such as tied/untied variants and predication modes (none explicit in the intrinsic names); those are the most likely places for backend regressions to surface. Immediate boundary coverage is intentional here: #1, #2, #32. Changes to range handling or constant materialization could invalidate expectations.

## Test/Build Signals
DejaGnu directives: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */ Local target configuration: No file-local target pragma is present. Macro-generated test entry points: 10 total; examples: sra_1_u32_tied1, sra_1_u32_tied2, sra_1_u32_untied, sra_2_u32_tied1, ... Expected instruction vocabulary observed in comments: usra, ret, mov, movprfx, lsr Immediate values exercised in the expected assembly include #1, #2, #32.
