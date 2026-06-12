# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-p8-17.c

## Purpose
Acts as a power8 swap-optimization regression test for `swaps-p8-17.c`, with the source comment emphasizing: Verify that we don't try to do permute removal in the presence of.

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_ste`, `vec_vsx_ld`. Defined entry points/helpers: `f`. Headers directly named by the file: `altivec.h`.

## Control Flow
There is little runtime control flow; the file mainly provides a compact expression that forces a specific optimizer or code-generator path, then relies on post-build scans to validate it.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-options "-mdejagnu-cpu=power8 -mvsx -O1" `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-mdejagnu-cpu=power8 -mvsx -O1" `.
