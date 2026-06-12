# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-shr.c

## Purpose
This runnable regression test checks a simple loop that writes scalar doubles into the real part of a `complex` struct array while zeroing the imaginary part. Even though the source is scalar C, the file lives among vector tests because it protects a transformation that used to miscompile under optimization.

## Important APIs/Data Structures
- Top-level entry points: `foo`, `main`.
- Macro/configuration surface: `LEN=30`.
- Local typedefs and vector aliases: `typedef struct { double r, i; } complex;`.

## Control Flow
`main` initializes representative vectors and expected outputs, then compares computed results with `vec_all_eq` or scalar equality before calling `abort` on failure. Helper entry points in this file include `foo`.

## Dependencies
- Headers included directly by this file: `stdlib.h`.
- Target/compiler options: `/* { dg-options "-O3 -fno-inline" } */`.

## Integration Points
The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source.

## Test/Build Signals
- `/* { dg-do run } */`
- `/* { dg-options "-O3 -fno-inline" } */`
