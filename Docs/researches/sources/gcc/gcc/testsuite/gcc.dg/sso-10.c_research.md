# Research: sources/gcc/gcc/testsuite/gcc.dg/sso-10.c

## Purpose
Exercises scalar_storage_order attribute semantics, diagnostics, and layout-sensitive code generation.

## Important APIs/Data Structures
Defined functions: main. Named aggregates struct S1. Key compiler/runtime entry points include __builtin_memcmp, __builtin_abort. Relevant file-scope state includes struct S1 my_s1 = { 0x12345678 }; unsigned char big_endian_pattern[4] = { 0x12, 0x34, 0x56, 0x78 }; unsigned char little_endian_pattern[4] = { 0x78, 0x56, 0x34, 0x12 }.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 3 conditional checks.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target int32plus } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Reverse storage-order support is brittle because type compatibility, address-taking rules, and byte layout all need to agree across passes.

## Test/Build Signals
dg-do expects `run`. Key options: `-fsso-struct=native`. Target-support filters or skip/xfail rules are active for this case.
