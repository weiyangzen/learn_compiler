# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bfloat16_vector_typecheck_2.c

## Purpose
This file belongs to the AArch64 BF16 regression family. Depending on the exact variant, it checks scalar moves, vector stack layout, target enabling via options or pragmas, invalid BF16 type combinations, or permissibility of BF16 scalar/vector language operations.

## Important APIs/Data Structures
Important local interfaces are `foo3`; `footest` together with BF16-related types from <arm_neon.h>. Relevant local types include `typedef bfloat16x8_t array_type[2];`; `typedef bfloat16x8_t some_other_type[is_an_int];`; `struct struct1 {`; `union union1 {`. Headers/templates referenced: `<arm_neon.h>`. Locally visible functions: `foo3`; `footest`. Important local types: `typedef bfloat16x8_t array_type[2];`; `typedef bfloat16x8_t some_other_type[is_an_int];`; `struct struct1 {`; `union union1 {`.

## Control Flow
Code-generation variants define small leaf functions whose expected assembly is written in comment regexes and enforced with `check-function-bodies`. Typecheck variants instead enumerate many assignments, casts, conditionals, and operators so the compiler must either accept the BF16 form or emit the `dg-error` attached to that exact expression.

## Dependencies
Dependencies are BF16 target requirements (`arm_v8_2a_bf16_neon_ok` and related options), BF16 headers such as `<arm_bf16.h>` or `<arm_neon.h>`, and sometimes `#pragma GCC target("+bf16")` to enable the extension locally. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
These tests integrate with several compiler layers at once: ACLE header exposure, scalar and vector BF16 ABI/code generation, target-feature enabling, and the C type system's treatment of BF16 scalar/vector conversions.

## Risks
BF16 is feature-gated and ABI-sensitive, so failures can stem from target-option handling as much as from code generation. The typecheck files are especially brittle because they pin exact diagnostics across a very large expression matrix.

## Test/Build Signals
Execution mode: `/* { dg-do assemble { target { aarch64*-*-* } } } */`. Target/options gates: `/* { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } } */`; `/* { dg-require-effective-target arm_v8_2a_bf16_neon_ok } */`; `/* { dg-add-options arm_v8_2a_bf16_neon } */`; `/* { dg-additional-options "-O3 --save-temps -Wno-pedantic" } */`. Expected diagnostics: `/* { dg-error {integer constant is too large for its type} "" {target *-*-*} 27 } */`; `/* { dg-error {cannot convert a value of type 'long int' to vector type '__Bfloat16x8_t' which has different size} ""...`; `bfloat16x8_t vector1_3 = is_a_float_vec; /* { dg-error {incompatible types when initializing type 'bfloat16x8_t' usin...`; `bfloat16x8_t vector1_4 = is_an_int_vec; /* { dg-error {incompatible types when initializing type 'bfloat16x8_t' using...`; `bfloat16x8_t vector1_5 = is_a_float16_vec; /* { dg-error {incompatible types when initializing type 'bfloat16x8_t' us...`; `bfloat16x8_t vector1_6 = is_a_double_pair; /* { dg-error {incompatible types when initializing type 'bfloat16x8_t' us...`.
