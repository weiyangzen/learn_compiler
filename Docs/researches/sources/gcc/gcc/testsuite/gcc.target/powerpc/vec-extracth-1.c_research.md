# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-extracth-1.c

## Purpose
This test validates `vec_extracth`, the Power10 high-half element extraction builtin that selects one element from two input vectors and returns it widened in a two-doubleword result vector. The individual source file chooses the source element width, whether the test is compile-only or runnable, and whether the instruction should be biased for default or forced big-endian code generation.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_all_eq`, `vec_extracth`.
- Top-level entry points: `main`.

## Control Flow
`main` initializes representative vectors and expected outputs, then compares computed results with `vec_all_eq` or scalar equality before calling `abort` on failure. Helper entry points in this file include no standalone helpers.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Effective-target gates: `/* { dg-require-effective-target power10_ok } */`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power10" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions. At a backend level, the file is tied to instruction selection in the PowerPC port, so mnemonic changes or different combine decisions can change the expected assembly without any source-level API changes.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source.

## Test/Build Signals
- `/* { dg-do run { target { power10_hw } } } */`
- `/* { dg-do link { target { ! power10_hw } } } */`
- `/* { dg-require-effective-target power10_ok } */`
- `/* { dg-options "-mdejagnu-cpu=power10" } */`
