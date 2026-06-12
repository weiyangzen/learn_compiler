# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-set-int.c

## Purpose
This compile-only test checks that `vec_insert` of scalar constants or memory values into byte, halfword, or word vectors is lowered with direct vector-insert support on Power9 rather than round-tripping through general-purpose register transfer sequences.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_insert`.
- Top-level entry points: `insert_0_0`, `insert_m1_1`, `insert_5_2`, `insert_mem_3`.

## Control Flow
The file is compile-only: each top-level function exists to force GCC to lower one recognizable idiom into target-specific instructions. The interesting control flow is therefore the sequence of independent helper functions (`insert_0_0`, `insert_m1_1`, `insert_5_2`, `insert_mem_3`), not a runtime `main`.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Effective-target gates: `/* { dg-require-effective-target powerpc_vsx } */`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions. At a backend level, the file is tied to instruction selection in the PowerPC port, so mnemonic changes or different combine decisions can change the expected assembly without any source-level API changes.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence.

## Test/Build Signals
- `/* { dg-do compile { target lp64 } } */`
- `/* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2" } */`
- `/* { dg-require-effective-target powerpc_vsx } */`
- `/* { dg-final { scan-assembler     "xxinsertw" } } */`
- `/* { dg-final { scan-assembler     "xxspltib"  } } */`
- `/* { dg-final { scan-assembler     "vspltisw"  } } */`
- `/* { dg-final { scan-assembler-not "mtvsrd"    } } */`
- `/* { dg-final { scan-assembler-not "mtvsrdd"   } } */`
- `/* { dg-final { scan-assembler-not "mtvsrwa"   } } */`
- `/* { dg-final { scan-assembler-not "mtvsrwz"   } } */`
- `/* { dg-final { scan-assembler-not "mfvsrd"    } } */`
- `/* { dg-final { scan-assembler-not "mfvsrwz"   } } */`
