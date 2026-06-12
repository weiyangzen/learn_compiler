# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-p8-12.c

## Purpose
Acts as a power8 swap-optimization regression test for `swaps-p8-12.c`, checking that GCC accepts the source and preserves the intended PowerPC-specific behavior.

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_splat_u32`, `vec_vsx_ld`, `vec_add`, `vec_sub`, `vec_sra`, `vec_vsx_st`. Defined entry points/helpers: `foo`, `init`, `main`. Important macros/templates: `N`. Notable file-scope data: `hey = tmp[3];` `cb[i] = 3 * i - 2048;` `cc[i] = -5 * i + 93;` `cd[i] = i + 14;` Headers directly named by the file: `altivec.h`.

## Control Flow
Execution centers on `main`, which initializes test inputs, invokes the builtin or helper under test, and aborts on the first mismatch. The dominant dynamic work is a bounded loop over arrays or vector lanes followed by mismatch checks.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-options "-mdejagnu-cpu=power8 -mvsx -O3" `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate. Runtime variants integrate with the DejaGnu executor through `abort()`, turning any semantic mismatch into a test failure.

## Risks
The test assumes specific vector alignment, so backend or harness changes that alter alignment-sensitive lowering could cause false negatives or expose latent bugs. Negative assembler scans are brittle: harmless instruction scheduling or mnemonic spelling changes can break the test without a semantic regression.

## Test/Build Signals
Harness mode/target gating: `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-mdejagnu-cpu=power8 -mvsx -O3" `. Success at runtime means the process returns normally without hitting `abort()`.
