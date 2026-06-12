# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/sm4ekey_u32.c

## Purpose
This source is a GCC AArch64 SVE/SVE2 ACLE assembly test for `sm4ekey_u32`. It uses named macro-generated functions and inline assembly regex comments to verify that the ACLE intrinsics in this file lower to the expected instructions and operand arrangements. Untied cases are present to make register-copy behavior observable in the final assembly. Tied operand cases are present to check that GCC can reuse the destination register when the intrinsic contract allows it. The file contains streaming-compatibility gating for SME2-enabled variants.

## Important APIs and Data Structures
Visible harness dependency: #include "test_sve_acle.h". Test macros used in this file: TEST_UNIFORM_Z. SVE data types visible in the source: svuint32_t. Intrinsic spellings exercised here include sve2, svsm4ekey, svsm4ekey_u32. Assembly mnemonics referenced by the expectations include sm4ekey, ret.

## Control Flow
The file is declarative and linear: each expectation comment block is followed by a single `TEST_*` macro invocation that emits one checkable function. There are 3 generated entry points in total; representative names are sm4ekey_u32_tied1, sm4ekey_u32_tied2, sm4ekey_u32_untied. The variants are organized around operand relationships and encoding edges such as tied versus untied registers, predication forms, scalar-immediate forms, and boundary immediates as applicable to this source.

## Dependencies
The only direct code dependency visible in the source is `test_sve_acle.h`, which supplies the test macros, type aliases, and check harness expected by these files. Build-time behavior is also conditioned by DejaGnu directives and, when present, file-local target pragmas. #pragma GCC target "+sve2-sm4"

## Integration Points
This file sits at the boundary between the ACLE front end and the AArch64 backend: the intrinsic spelling must map to the correct GCC builtin, the builtin must preserve the intended operand ties/predication form, and final code generation must match the assembly regex baked into the test comments. For store-count tests, the integration point also includes address-folding and vector-length scaled offset formation. For narrowing or dual-type tests, the integration point includes lane-width selection and signedness handling.

## Risks
The checks are regex-based `check-function-bodies` expectations, so small instruction-selection or register-allocation changes can break the test even when semantics stay correct. Operand-shaping coverage depends on patterns such as tied/untied variants and predication modes (none explicit in the intrinsic names); those are the most likely places for backend regressions to surface. Target-feature gating is part of the file contract, so toolchain configuration and multilib differences can change whether the source assembles, only compiles, or is skipped.

## Test/Build Signals
DejaGnu directives: /* { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } } */; /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */ Local target configuration: #pragma GCC target "+sve2-sm4" Macro-generated test entry points: 3 total; examples: sm4ekey_u32_tied1, sm4ekey_u32_tied2, sm4ekey_u32_untied Expected instruction vocabulary observed in comments: sm4ekey, ret
