# Research: sources/gcc/gcc/testsuite/gcc.dg/sso-6.c

## Purpose
Test support of scalar_storage_order pragma. Exercises scalar_storage_order attribute semantics, diagnostics, and layout-sensitive code generation.

## Important APIs/Data Structures
Defined functions: main. Named aggregates struct S1, struct __attribute__, struct S3, struct S5, struct S2. Key compiler/runtime entry points include __builtin_memcmp, __builtin_abort. Relevant file-scope state includes struct S1 my_s1 = { 0x12345678 }; struct S2 my_s2 = { 0x12345678 }; struct S3 my_s3 = { 0x12345678 }; struct S4 my_s4 = { 0x12345678 }.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 7 conditional checks.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target int32plus } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Reverse storage-order support is brittle because type compatibility, address-taking rules, and byte layout all need to agree across passes.

## Test/Build Signals
dg-do expects `run`. Observed test signals include `dg-warning`. Target-support filters or skip/xfail rules are active for this case.
