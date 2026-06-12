# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-cmp.c

## Purpose
Acts as a vector comparison builtin codegen test for `vec-cmp.c`, checking that GCC accepts the source and preserves the intended PowerPC-specific behavior.

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_cmple`, `vec_cmpge`, `vec_cmpgt`, `vec_cmplt`. Defined entry points/helpers: `cmple_sc`, `cmple_uc`, `cmple_ss`, `cmple_us`, `cmple_si`, `cmple_ui`, `cmple_sl`, `cmple_ul`, `cmple_f`, `cmple_d`. Headers directly named by the file: `altivec.h`.

## Control Flow
There is little runtime control flow; the file mainly provides a compact expression that forces a specific optimizer or code-generator path, then relies on post-build scans to validate it.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-options "-O2 -mdejagnu-cpu=power8 -mvsx" `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-O2 -mdejagnu-cpu=power8 -mvsx" `.
