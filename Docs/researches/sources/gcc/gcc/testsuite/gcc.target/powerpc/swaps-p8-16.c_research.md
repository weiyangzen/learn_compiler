# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-p8-16.c

## Purpose
Acts as a power8 swap-optimization regression test for `swaps-p8-16.c`, checking that GCC accepts the source and preserves the intended PowerPC-specific behavior.

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_mul`, `vec_splats`, `vec_madd`. Defined entry points/helpers: `foo`, `main`. Important macros/templates: `N`, `M`. Notable file-scope data: `brow = cb[i][0];` `brow = cb[i][1];` `brow = cb[i][2];` `brow = cb[i][3];` Headers directly named by the file: `altivec.h`.

## Control Flow
Execution centers on `main`, which initializes test inputs, invokes the builtin or helper under test, and aborts on the first mismatch. The dominant dynamic work is a bounded loop over arrays or vector lanes followed by mismatch checks.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-mdejagnu-cpu=power8 -mvsx -O3" `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate. Runtime variants integrate with the DejaGnu executor through `abort()`, turning any semantic mismatch into a test failure.

## Risks
Negative assembler scans are brittle: harmless instruction scheduling or mnemonic spelling changes can break the test without a semantic regression.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `; `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-mdejagnu-cpu=power8 -mvsx -O3" `. Success at runtime means the process returns normally without hitting `abort()`.
