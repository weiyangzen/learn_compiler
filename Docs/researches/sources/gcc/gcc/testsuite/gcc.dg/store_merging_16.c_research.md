# Research: sources/gcc/gcc/testsuite/gcc.dg/store_merging_16.c

## Purpose
Runtime test that byte-reversal store sequences are recognized and converted to merged bswap-based stores on selected 64-bit targets. These tests probe the tree store-merging pass across structs, arrays, bitfields, aliasing, endianness, and constant initialization patterns.

## Important APIs/Data Structures
Local helpers/functions under test: `endian`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `main`. Important data structures/types: `S`, `T`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. Target gating matters: /* { dg-do run { target { lp64 && { i?86-*-* x86_64-*-* powerpc*-*-* aarch64*-*-* } } } } */ /* { dg-require-effective-target store_merge } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fno-tree-vectorize -fdump-tree-store-merging" } */

## Integration Points
Primary integration point: the tree store-merging pass and, for some cases, follow-on lowering that materializes wider stores or byte swaps. Builtin-facing touchpoints include `__builtin_abort`, `__builtin_bswap32`, `__builtin_bswap64`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it.

## Test/Build Signals
Key directives: /* { dg-do run { target { lp64 && { i?86-*-* x86_64-*-* powerpc*-*-* aarch64*-*-* } } } } */ /* { dg-require-effective-target store_merge } */ /* { dg-options "-O2 -fno-tree-vectorize -fdump-tree-store-merging" } */ /* { dg-final { scan-tree-dump-times "Merging successful" 7 "store-merging" } } */ /* { dg-final { scan-tree-dump-times "__builtin_bswap64" 2 "store-merging" } } */ /* { dg-final { scan-tree-dump-times "__builtin_bswap32" 4 "store-merging" } } */ Runtime success is encoded as the absence of abort calls after the helper sequence runs.
