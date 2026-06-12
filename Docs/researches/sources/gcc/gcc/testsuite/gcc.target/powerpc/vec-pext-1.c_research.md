# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-pext-1.c

## Purpose
This file tests `vec_pext`, the Power10 parallel bit extract builtin on `vector unsigned long long`. It confirms that mask-selected bits are compacted into the low-order bits of each destination lane and that the compiler maps the builtin to the expected ISA 3.1 instruction when requested.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_pext`, `vec_all_eq`.

## Control Flow
The file follows the standard GCC testsuite pattern: small wrappers or a compact `main` are used only to expose one backend behavior, with failures reported through `abort` or through DejaGNU assembler/dump scans rather than through a custom framework.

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
