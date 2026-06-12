# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-splat-constant-v8hi.c

## Purpose
This compile-only constant-materialization test checks whether GCC recognizes splattable scalar or vector constants and emits Power10 immediate splat instructions (`xxspltidp`, `xxspltiw`, `xxspltib`, or classic `vsplt*`) instead of loading constants from memory.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_splats`.
- Top-level entry points: `v8hi_const_1`, `v8hi_const_126`, `v8hi_const_1023`, `v8hi_splats_1`, `v8hi_splats_126`, `v8hi_splats_1023`, `v8hi_const_1023_1000`.

## Control Flow
The file is compile-only: each top-level function exists to force GCC to lower one recognizable idiom into target-specific instructions. The interesting control flow is therefore the sequence of independent helper functions (`v8hi_const_1`, `v8hi_const_126`, `v8hi_const_1023`, `v8hi_splats_1`, `v8hi_splats_126`, `v8hi_splats_1023`, `v8hi_const_1023_1000`), not a runtime `main`.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Effective-target gates: `/* { dg-require-effective-target power10_ok } */`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power10 -O2" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions. At a backend level, the file is tied to instruction selection in the PowerPC port, so mnemonic changes or different combine decisions can change the expected assembly without any source-level API changes.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-require-effective-target power10_ok } */`
- `/* { dg-options "-mdejagnu-cpu=power10 -O2" } */`
- `/* { dg-final { scan-assembler-times {\mxxspltiw\M}  5 } } */`
- `/* { dg-final { scan-assembler-times {\mvspltish\M}  2 } } */`
- `/* { dg-final { scan-assembler-not   {\mxxspltib\M}    } } */`
- `/* { dg-final { scan-assembler-not   {\mvupklsb\M}     } } */`
- `/* { dg-final { scan-assembler-not   {\mlxvx?\M}       } } */`
- `/* { dg-final { scan-assembler-not   {\mplxv\M}        } } */`
