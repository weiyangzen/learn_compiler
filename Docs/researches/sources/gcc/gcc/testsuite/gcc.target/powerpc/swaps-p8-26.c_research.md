# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-p8-26.c

## Purpose
Acts as a power8 swap-optimization regression test for `swaps-p8-26.c`, with the source comment emphasizing: Verify that swap optimization does not interfere with unaligned.

## Important APIs/Data Structures
Key builtins/intrinsics: `__builtin_vec_xl`, `__builtin_vec_mul`, `__builtin_vec_xst`. Defined entry points/helpers: `pr79044`. Headers directly named by the file: `altivec.h`.

## Control Flow
There is little runtime control flow; the file mainly provides a compact expression that forces a specific optimizer or code-generator path, then relies on post-build scans to validate it.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-mdejagnu-cpu=power8 -mvsx -O3 " `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
Negative assembler scans are brittle: harmless instruction scheduling or mnemonic spelling changes can break the test without a semantic regression.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `; `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-mdejagnu-cpu=power8 -mvsx -O3 " `.
