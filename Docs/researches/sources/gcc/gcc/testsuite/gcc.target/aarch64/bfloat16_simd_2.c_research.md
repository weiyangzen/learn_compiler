# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bfloat16_simd_2.c

## Purpose
This file belongs to the AArch64 BF16 regression family. Depending on the exact variant, it checks scalar moves, vector stack layout, target enabling via options or pragmas, invalid BF16 type combinations, or permissibility of BF16 scalar/vector language operations.

## Important APIs/Data Structures
Important local interfaces are `target`; `stacktest2`; `stacktest3`; `stacktest4`; `stacktest5`; `stacktest6`; `stacktest7`; `stacktest8`; `c2`; `c3` together with BF16-related types from <arm_neon.h>. Relevant local types include `typedef bfloat16_t v8bf __attribute__((vector_size(16)));`; `typedef bfloat16_t v16bf __attribute__((vector_size(32)));`; `typedef bfloat16_t v32bf __attribute__((vector_size(64)));`; `typedef bfloat16_t v64bf __attribute__((vector_size(128)));`; `typedef bfloat16_t v128bf __attribute__((vector_size(256)));`; `typedef bfloat16_t v2bf __attribute__((vector_size(4)));`. Headers/templates referenced: `<arm_neon.h>`. Locally visible functions: `target`; `stacktest2`; `stacktest3`; `stacktest4`; `stacktest5`; `stacktest6`; `stacktest7`; `stacktest8`; `c2`; `c3`. Important local types: `typedef bfloat16_t v8bf __attribute__((vector_size(16)));`; `typedef bfloat16_t v16bf __attribute__((vector_size(32)));`; `typedef bfloat16_t v32bf __attribute__((vector_size(64)));`; `typedef bfloat16_t v64bf __attribute__((vector_size(128)));`; `typedef bfloat16_t v128bf __attribute__((vector_size(256)));`; `typedef bfloat16_t v2bf __attribute__((vector_size(4)));`. Notable builtin/intrinsic calls: `vector_size`.

## Control Flow
Code-generation variants define small leaf functions whose expected assembly is written in comment regexes and enforced with `check-function-bodies`. Typecheck variants instead enumerate many assignments, casts, conditionals, and operators so the compiler must either accept the BF16 form or emit the `dg-error` attached to that exact expression.

## Dependencies
Dependencies are BF16 target requirements (`arm_v8_2a_bf16_neon_ok` and related options), BF16 headers such as `<arm_bf16.h>` or `<arm_neon.h>`, and sometimes `#pragma GCC target("+bf16")` to enable the extension locally. Target features are also adjusted locally with `#pragma GCC target`. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
These tests integrate with several compiler layers at once: ACLE header exposure, scalar and vector BF16 ABI/code generation, target-feature enabling, and the C type system's treatment of BF16 scalar/vector conversions.

## Risks
BF16 is feature-gated and ABI-sensitive, so failures can stem from target-option handling as much as from code generation. The typecheck files are especially brittle because they pin exact diagnostics across a very large expression matrix.

## Test/Build Signals
Execution mode: `/* { dg-do assemble { target { aarch64*-*-* } } } */`. Target/options gates: `/* { dg-require-effective-target arm_v8_2a_bf16_neon_ok } */`; `/* { dg-additional-options "-march=armv8.2-a -O3 --save-temps" } */`. Assembler/dump checks: `/* { dg-final { check-function-bodies "**" "" } } */`.
