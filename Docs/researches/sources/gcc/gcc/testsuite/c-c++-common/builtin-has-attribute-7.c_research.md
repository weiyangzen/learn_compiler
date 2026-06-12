# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute-7.c

## Purpose
Verify that __builtin_has_attribute detects attributes aligned and packed in various forms of array dereferencing and indirection expressions correspondingly to __alignof__. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_has_attribute`.

## Important APIs and Data Structures
- Functions under test: `test_arrays`, `test_pointers`, `test_function_call`, `test_compound_literal`, `A`, `A3`, `test_ternary_expression`, `test_comma_expression`.
- Builtin entry points: `__builtin_has_attribute`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct S8`, `struct S64`, `typedef I8`, `typedef P16_I8`, `typedef P_P16_I8`, `typedef P32_P_P16_I8`, `typedef P_P32_P_P16_I8`, `typedef P64_P_P32_P_P16_I8`.

## Control Flow
Control flow is declaration-driven. Helper macros expand into compile-time queries, and the compiler front end is expected to accept or reject each query without needing a meaningful runtime path.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-Wall -Wno-unused -ftrack-macro-expansion=0" }`.
- Target gating matters: `{ dg-require-effective-target size24plus } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute-7.c`, so exact source spelling and line placement are part of the contract.

## Risks
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-Wall -Wno-unused -ftrack-macro-expansion=0" }`.
- Target gating: `{ dg-require-effective-target size24plus } */`.
