# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-rlmi-rlnm.c

## Purpose
This compile-only test verifies lowering of rotate-left-mask-insert and rotate-left-and-mask builtins (`vec_rlmi`, `vec_vrlnm`, and `vec_rlnm`) for word and doubleword vectors on Power9.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_rlmi`, `vec_vrlnm`, `vec_rlnm`.
- Top-level entry points: `rlmi_test_1`, `rlmi_test_2`, `vrlnm_test_1`, `vrlnm_test_2`, `rlnm_test_1`, `rlnm_test_2`.

## Control Flow
The file is compile-only: each top-level function exists to force GCC to lower one recognizable idiom into target-specific instructions. The interesting control flow is therefore the sequence of independent helper functions (`rlmi_test_1`, `rlmi_test_2`, `vrlnm_test_1`, `vrlnm_test_2`, `rlnm_test_1`, `rlnm_test_2`), not a runtime `main`.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Effective-target gates: `/* { dg-require-effective-target p9vector_hw } */`.
- Target/compiler options: `/* { dg-options "-O2 -mdejagnu-cpu=power9" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions. At a backend level, the file is tied to instruction selection in the PowerPC port, so mnemonic changes or different combine decisions can change the expected assembly without any source-level API changes.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence.

## Test/Build Signals
- `/* { dg-do compile }`
- `/* { dg-require-effective-target p9vector_hw } */`
- `/* { dg-options "-O2 -mdejagnu-cpu=power9" } */`
- `/* { dg-final { scan-assembler-times "vrlwmi" 1 } } */`
- `/* { dg-final { scan-assembler-times "vrldmi" 1 } } */`
- `/* { dg-final { scan-assembler-times "splt" 2 } } */`
- `/* { dg-final { scan-assembler-times "vslw" 1 } } */`
- `/* { dg-final { scan-assembler-times "vsld" 1 } } */`
- `/* { dg-final { scan-assembler-times "xxlor" 4 } } */`
- `/* { dg-final { scan-assembler-times "vrlwnm" 2 } } */`
- `/* { dg-final { scan-assembler-times "vrldnm" 2 } } */`
