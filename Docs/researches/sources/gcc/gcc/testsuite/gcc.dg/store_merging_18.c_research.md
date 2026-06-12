# Research: sources/gcc/gcc/testsuite/gcc.dg/store_merging_18.c

## Purpose
Runtime regression for two-byte merge patterns combining normal and complemented bytes without explicit alignment assumptions. These tests probe the tree store-merging pass across structs, arrays, bitfields, aliasing, endianness, and constant initialization patterns.

## Important APIs/Data Structures
Local helpers/functions under test: `foo`, `bar`, `baz`, `main`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. Target gating matters: /* { dg-final { scan-tree-dump-times "Merging successful" 3 "store-merging" { target { store_merge && { ! arm*-*-* } } xfail *-*-* } } } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fno-tree-vectorize -fdump-tree-store-merging" } */

## Integration Points
Primary integration point: the tree store-merging pass and, for some cases, follow-on lowering that materializes wider stores or byte swaps. Builtin-facing touchpoints include `__builtin_abort`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it. The file already documents an expected-failure history, so pass interactions around two-byte merges are a known maintenance hotspot.

## Test/Build Signals
Key directives: /* { dg-do run } */ /* { dg-options "-O2 -fno-tree-vectorize -fdump-tree-store-merging" } */ /* { dg-final { scan-tree-dump-times "Merging successful" 3 "store-merging" { target { store_merge && { ! arm*-*-* } } xfail *-*-* } } } */ Runtime success is encoded as the absence of abort calls after the helper sequence runs.
