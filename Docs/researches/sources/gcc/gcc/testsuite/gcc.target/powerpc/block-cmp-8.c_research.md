# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/block-cmp-8.c

## Purpose
This file checks how the PowerPC backend lowers fixed-size `memcmp`, including when it inlines the compare, uses overlap-aware loads, or falls back to the library call path.

## Important APIs/Data Structures
- Defined entry points: No standalone entry points are defined in this file; it is intended to be included or consumed by another testsuite translation unit.
- Key builtins/intrinsics: None in this file.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch.

## Dependencies
Headers: `../../gcc.dg/memcmp-1.c`. Target gating is expressed through `/* { dg-require-effective-target powerpc64 } */`. Compilation settings come from `/* { dg-options "-O2 -mpowerpc64" } */`. The runtime logic is delegated to the shared include `../../gcc.dg/memcmp-1.c`.

## Integration Points
Shared local helpers are pulled in through `../../gcc.dg/memcmp-1.c`. Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run { target ilp32 } } */`
- Options: `/* { dg-options "-O2 -mpowerpc64" } */`
- Target gates: `/* { dg-require-effective-target powerpc64 } */`
