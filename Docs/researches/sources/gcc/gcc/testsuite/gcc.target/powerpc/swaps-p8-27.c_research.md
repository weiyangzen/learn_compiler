# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-p8-27.c

## Purpose
Acts as a power8 swap-optimization regression test for `swaps-p8-27.c`, with the source comment emphasizing: Verify that swap optimization works correctly for a VSX direct splat..

## Important APIs/Data Structures
Key builtins/intrinsics: `__builtin_vsx_xxpermdi`, `__vector`, `__builtin_isunordered`, `__builtin_vec_vsx_ld`, `__builtin_vec_splat`, `__builtin_vec_cmpeq`. Defined entry points/helpers: `foo`. Notable file-scope data: `e.d[1] = s1[1];` `&& s1[0] == s2[0] ? -1 : 0;`

## Control Flow
There is little runtime control flow; the file mainly provides a compact expression that forces a specific optimizer or code-generator path, then relies on post-build scans to validate it.

## Dependencies
DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-mdejagnu-cpu=power8 -mvsx -O3 " `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `; `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-mdejagnu-cpu=power8 -mvsx -O3 " `.
