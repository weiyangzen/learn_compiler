# Research: sources/gcc/gcc/testsuite/gcc.target/i386/funcspec-11.c

## Purpose
This file exercises x86 function-specific options such as `__attribute__((target(...)))` or `#pragma GCC target` under compile. The immediate scenario is `PR target/36936`, and the test keeps the source small so backend feature selection can be validated from diagnostics, runtime behavior, or final assembly.

## Important APIs/data structures
Locally defined routines: `foo`. Attributes that steer backend behavior: `__target__("arch=i686")`.

## Control flow
The file defines `foo` as a minimal control-flow skeleton. Those routines exist only to make a backend choice visible enough for the DejaGnu scans.

## Dependencies
The DejaGnu harness also depends on target gating: `/* { dg-require-effective-target ia32 } */`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `cmov`. Compiler-option integration is explicit through `-O2 -march=i386 -mtune=i686`.

## Risks
Because the file is intentionally minimal, most maintenance risk sits in hidden assumptions: target feature availability, GCC-specific builtins or attributes, and DejaGnu scan patterns that can become stale as the backend evolves.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -march=i386 -mtune=i686`. Target gating: `/* { dg-require-effective-target ia32 } */`. Final checks: `/* { dg-final { scan-assembler "cmov" } } */`.
