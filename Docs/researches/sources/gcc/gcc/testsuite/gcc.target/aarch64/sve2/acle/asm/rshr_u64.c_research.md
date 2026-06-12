# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/rshr_u64.c

## Purpose
This source is a GCC AArch64 SVE/SVE2 ACLE assembly test for `rshr_u64`. It uses named macro-generated functions and inline assembly regex comments to verify that the ACLE intrinsics in this file lower to the expected instructions and operand arrangements. Untied cases are present to make register-copy behavior observable in the final assembly. Tied operand cases are present to check that GCC can reuse the destination register when the intrinsic contract allows it. Expected `movprfx` setup is part of the contract in at least some cases, so the test is sensitive to predication and register allocation details.

## Important APIs and Data Structures
Visible harness dependency: #include "test_sve_acle.h". Test macros used in this file: TEST_UNIFORM_Z. SVE data types visible in the source: svuint64_t. Intrinsic spellings exercised here include svrshr_m, svrshr_n_u64_m, svrshr_n_u64_x, svrshr_n_u64_z, svrshr_x, svrshr_z. Assembly mnemonics referenced by the expectations include urshr, ret, movprfx.

## Control Flow
The file is declarative and linear: each expectation comment block is followed by a single `TEST_*` macro invocation that emits one checkable function. There are 18 generated entry points in total; representative names are rshr_1_u64_m_tied1, rshr_1_u64_m_untied, rshr_2_u64_m_tied1, rshr_2_u64_m_untied, .... The variants are organized around operand relationships and encoding edges such as tied versus untied registers, predication forms, scalar-immediate forms, and boundary immediates as applicable to this source.

## Dependencies
The only direct code dependency visible in the source is `test_sve_acle.h`, which supplies the test macros, type aliases, and check harness expected by these files. Build-time behavior is also conditioned by DejaGnu directives and, when present, file-local target pragmas. No file-local target pragma is present.

## Integration Points
This file sits at the boundary between the ACLE front end and the AArch64 backend: the intrinsic spelling must map to the correct GCC builtin, the builtin must preserve the intended operand ties/predication form, and final code generation must match the assembly regex baked into the test comments. For store-count tests, the integration point also includes address-folding and vector-length scaled offset formation. For narrowing or dual-type tests, the integration point includes lane-width selection and signedness handling.

## Risks
The checks are regex-based `check-function-bodies` expectations, so small instruction-selection or register-allocation changes can break the test even when semantics stay correct. Operand-shaping coverage depends on patterns such as tied/untied variants and predication modes (_m, _z, _x); those are the most likely places for backend regressions to surface. Immediate boundary coverage is intentional here: #1, #2, #64. Changes to range handling or constant materialization could invalidate expectations.

## Test/Build Signals
DejaGnu directives: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */ Local target configuration: No file-local target pragma is present. Macro-generated test entry points: 18 total; examples: rshr_1_u64_m_tied1, rshr_1_u64_m_untied, rshr_2_u64_m_tied1, rshr_2_u64_m_untied, ... Expected instruction vocabulary observed in comments: urshr, ret, movprfx Immediate values exercised in the expected assembly include #1, #2, #64.
