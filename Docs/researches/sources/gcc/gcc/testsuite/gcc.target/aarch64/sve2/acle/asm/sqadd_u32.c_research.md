# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/sqadd_u32.c

## Purpose
This source is a GCC AArch64 SVE/SVE2 ACLE assembly test for `sqadd_u32`. It uses named macro-generated functions and inline assembly regex comments to verify that the ACLE intrinsics in this file lower to the expected instructions and operand arrangements. The test mixes different signedness or widths across operands, which is visible in the dual-type test macros. Untied cases are present to make register-copy behavior observable in the final assembly. Tied operand cases are present to check that GCC can reuse the destination register when the intrinsic contract allows it. Expected `movprfx` setup is part of the contract in at least some cases, so the test is sensitive to predication and register allocation details.

## Important APIs and Data Structures
Visible harness dependency: #include "test_sve_acle.h". Test macros used in this file: TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_UNIFORM_ZX, TEST_UNIFORM_Z. SVE data types visible in the source: svint32_t, svuint32_t. Intrinsic spellings exercised here include svsqadd_m, svsqadd_n_u32_m, svsqadd_n_u32_x, svsqadd_n_u32_z, svsqadd_u32_m, svsqadd_u32_x, svsqadd_u32_z, svsqadd_x, .... Assembly mnemonics referenced by the expectations include usqadd, ret, mov, movprfx, uqadd.

## Control Flow
The file is declarative and linear: each expectation comment block is followed by a single `TEST_*` macro invocation that emits one checkable function. There are 39 generated entry points in total; representative names are sqadd_u32_m_tied1, sqadd_u32_m_tied2, sqadd_u32_m_untied, sqadd_w0_u32_m_tied1, .... The variants are organized around operand relationships and encoding edges such as tied versus untied registers, predication forms, scalar-immediate forms, and boundary immediates as applicable to this source.

## Dependencies
The only direct code dependency visible in the source is `test_sve_acle.h`, which supplies the test macros, type aliases, and check harness expected by these files. Build-time behavior is also conditioned by DejaGnu directives and, when present, file-local target pragmas. No file-local target pragma is present.

## Integration Points
This file sits at the boundary between the ACLE front end and the AArch64 backend: the intrinsic spelling must map to the correct GCC builtin, the builtin must preserve the intended operand ties/predication form, and final code generation must match the assembly regex baked into the test comments. For store-count tests, the integration point also includes address-folding and vector-length scaled offset formation. For narrowing or dual-type tests, the integration point includes lane-width selection and signedness handling.

## Risks
The checks are regex-based `check-function-bodies` expectations, so small instruction-selection or register-allocation changes can break the test even when semantics stay correct. Operand-shaping coverage depends on patterns such as tied/untied variants and predication modes (_m, _z, _x); those are the most likely places for backend regressions to surface. Immediate boundary coverage is intentional here: #1, #127, #128, #255, #-1, #-127, #-128. Changes to range handling or constant materialization could invalidate expectations. One or more expectations are explicitly marked `xfail`, which signals known instability or backend limitations that should not be treated as clean passes.

## Test/Build Signals
DejaGnu directives: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */ Local target configuration: No file-local target pragma is present. Macro-generated test entry points: 39 total; examples: sqadd_u32_m_tied1, sqadd_u32_m_tied2, sqadd_u32_m_untied, sqadd_w0_u32_m_tied1, ... Expected instruction vocabulary observed in comments: usqadd, ret, mov, movprfx, uqadd The source contains `xfail` markers inside named expectations. Immediate values exercised in the expected assembly include #1, #127, #128, #255, #-1, #-127, #-128.
