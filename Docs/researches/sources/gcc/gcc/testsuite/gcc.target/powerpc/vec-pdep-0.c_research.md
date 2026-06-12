# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-pdep-0.c

## Purpose
This file tests `vec_pdep`, the Power10 parallel bit deposit builtin on `vector unsigned long long`. It uses paired source and mask vectors to verify that selected source bits are deposited into the mask-defined destinations in each lane independently.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_pdep`, `vec_all_eq`.
- Top-level entry points: `vectors_equal`, `main`.

## Control Flow
`main` initializes representative vectors and expected outputs, then compares computed results with `vec_all_eq` or scalar equality before calling `abort` on failure. Helper entry points in this file include `vectors_equal`.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power10" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions. At a backend level, the file is tied to instruction selection in the PowerPC port, so mnemonic changes or different combine decisions can change the expected assembly without any source-level API changes.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-mdejagnu-cpu=power10" } */`
- `/* { dg-final { scan-assembler {\mvpdepd\M} } } */`
