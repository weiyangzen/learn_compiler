# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bfloat16_scalar_typecheck.c

## Purpose
This file belongs to the AArch64 BF16 regression family. Depending on the exact variant, it checks scalar moves, vector stack layout, target enabling via options or pragmas, invalid BF16 type combinations, or permissibility of BF16 scalar/vector language operations.

## Important APIs/Data Structures
Important local interfaces are `foo1`; `foo2`; `footest` together with BF16-related types from <arm_neon.h>. Relevant local types include `typedef bfloat16_t array_type[2];`; `typedef bfloat16_t some_other_type[is_an_int];`; `struct struct1 {`; `union union1 {`. Headers/templates referenced: `<arm_neon.h>`. Locally visible functions: `foo1`; `foo2`; `footest`. Important local types: `typedef bfloat16_t array_type[2];`; `typedef bfloat16_t some_other_type[is_an_int];`; `struct struct1 {`; `union union1 {`.

## Control Flow
Code-generation variants define small leaf functions whose expected assembly is written in comment regexes and enforced with `check-function-bodies`. Typecheck variants instead enumerate many assignments, casts, conditionals, and operators so the compiler must either accept the BF16 form or emit the `dg-error` attached to that exact expression.

## Dependencies
Dependencies are BF16 target requirements (`arm_v8_2a_bf16_neon_ok` and related options), BF16 headers such as `<arm_bf16.h>` or `<arm_neon.h>`, and sometimes `#pragma GCC target("+bf16")` to enable the extension locally. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
These tests integrate with several compiler layers at once: ACLE header exposure, scalar and vector BF16 ABI/code generation, target-feature enabling, and the C type system's treatment of BF16 scalar/vector conversions.

## Risks
BF16 is feature-gated and ABI-sensitive, so failures can stem from target-option handling as much as from code generation. The typecheck files are especially brittle because they pin exact diagnostics across a very large expression matrix.

## Test/Build Signals
Execution mode: `/* { dg-do assemble { target { aarch64*-*-* } } } */`. Target/options gates: `/* { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } } */`; `/* { dg-require-effective-target arm_v8_2a_bf16_neon_ok } */`; `/* { dg-add-options arm_v8_2a_bf16_neon } */`; `/* { dg-additional-options "-Wno-pedantic -O3 --save-temps" } */`. Expected diagnostics: `0 ? bfloat_ptr : float_ptr; /* { dg-error {pointer type mismatch in conditional expression} } */`; `0 ? float_ptr : bfloat_ptr; /* { dg-error {pointer type mismatch in conditional expression} } */`; `~scalar0; /* { dg-error {wrong type argument to bit-complement} } */`; `*scalar0; /* { dg-error {invalid type argument of unary '\*'} } */`.
