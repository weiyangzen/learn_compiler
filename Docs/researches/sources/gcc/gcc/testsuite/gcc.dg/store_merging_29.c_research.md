# Research: sources/gcc/gcc/testsuite/gcc.dg/store_merging_29.c

## Purpose
Runtime regression around separated byte writes plus memcpy-initialized bytes inside a large array, with endianness-sensitive dump expectations. These tests probe the tree store-merging pass across structs, arrays, bitfields, aliasing, endianness, and constant initialization patterns.

## Important APIs/Data Structures
Local helpers/functions under test: `bar`, `main`. Important data structures/types: `T`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. Target gating matters: /* { dg-require-effective-target store_merge } */ /* { dg-final { scan-tree-dump "New sequence of 3 stores to replace old one of 6 stores" "store-merging" { target { le && { ! arm*-*-* } } } } } */ /* { dg-final { scan-tree-dump "New sequence of \[34] stores to replace old one of 6 stores" "store-merging" { target { be && { ! arm*-*-* } } } } } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fno-tree-vectorize -fdump-tree-store-merging-details" } */

## Integration Points
Primary integration point: the tree store-merging pass and, for some cases, follow-on lowering that materializes wider stores or byte swaps. Builtin-facing touchpoints include `__builtin_abort`, `__builtin_memcmp`, `__builtin_memcpy`, `__builtin_memset`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it.

## Test/Build Signals
Key directives: /* { dg-do run { target int32 } } */ /* { dg-require-effective-target store_merge } */ /* { dg-options "-O2 -fno-tree-vectorize -fdump-tree-store-merging-details" } */ /* { dg-final { scan-tree-dump "New sequence of 3 stores to replace old one of 6 stores" "store-merging" { target { le && { ! arm*-*-* } } } } } */ /* { dg-final { scan-tree-dump "New sequence of \[34] stores to replace old one of 6 stores" "store-merging" { target { be && { ! arm*-*-* } } } } } */ Runtime success is encoded as the absence of abort calls after the helper sequence runs.
