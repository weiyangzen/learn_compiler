# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/rsubhnb_u64.c

## Purpose
This source is a GCC AArch64 SVE/SVE2 ACLE assembly test for `rsubhnb_u64`. It uses named macro-generated functions and inline assembly regex comments to verify that the ACLE intrinsics in this file lower to the expected instructions and operand arrangements. The result type narrows or otherwise changes width relative to the input vectors, so the test also covers lane-shape conversion in the builtin mapping. Untied cases are present to make register-copy behavior observable in the final assembly. Tied operand cases are present to check that GCC can reuse the destination register when the intrinsic contract allows it.

## Important APIs and Data Structures
Visible harness dependency: #include "test_sve_acle.h". Test macros used in this file: TEST_TYPE_CHANGE_Z, TEST_TYPE_CHANGE_ZX. SVE data types visible in the source: svuint32_t, svuint64_t. Intrinsic spellings exercised here include svrsubhnb, svrsubhnb_n_u64, svrsubhnb_u64. Assembly mnemonics referenced by the expectations include rsubhnb, ret, mov.

## Control Flow
The file is declarative and linear: each expectation comment block is followed by a single `TEST_*` macro invocation that emits one checkable function. There are 7 generated entry points in total; representative names are rsubhnb_u64_tied1, rsubhnb_u64_tied2, rsubhnb_u64_untied, rsubhnb_x0_u64_tied1, .... The variants are organized around operand relationships and encoding edges such as tied versus untied registers, predication forms, scalar-immediate forms, and boundary immediates as applicable to this source.

## Dependencies
The only direct code dependency visible in the source is `test_sve_acle.h`, which supplies the test macros, type aliases, and check harness expected by these files. Build-time behavior is also conditioned by DejaGnu directives and, when present, file-local target pragmas. No file-local target pragma is present.

## Integration Points
This file sits at the boundary between the ACLE front end and the AArch64 backend: the intrinsic spelling must map to the correct GCC builtin, the builtin must preserve the intended operand ties/predication form, and final code generation must match the assembly regex baked into the test comments. For store-count tests, the integration point also includes address-folding and vector-length scaled offset formation. For narrowing or dual-type tests, the integration point includes lane-width selection and signedness handling.

## Risks
The checks are regex-based `check-function-bodies` expectations, so small instruction-selection or register-allocation changes can break the test even when semantics stay correct. Operand-shaping coverage depends on patterns such as tied/untied variants and predication modes (none explicit in the intrinsic names); those are the most likely places for backend regressions to surface. Immediate boundary coverage is intentional here: #11. Changes to range handling or constant materialization could invalidate expectations.

## Test/Build Signals
DejaGnu directives: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */ Local target configuration: No file-local target pragma is present. Macro-generated test entry points: 7 total; examples: rsubhnb_u64_tied1, rsubhnb_u64_tied2, rsubhnb_u64_untied, rsubhnb_x0_u64_tied1, ... Expected instruction vocabulary observed in comments: rsubhnb, ret, mov Immediate values exercised in the expected assembly include #11.
