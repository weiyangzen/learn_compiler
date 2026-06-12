# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-cg.c

## Purpose
Acts as a vector compare-greater builtin test for `vec-cg.c`, with the source comment emphasizing: Test code generation of vector built-ins.  We don't have this for.

## Important APIs/Data Structures
Key builtins/intrinsics: `__builtin_altivec_lvxl`, `vec_lvxl`. Defined entry points/helpers: `b`. Headers directly named by the file: `altivec.h`.

## Control Flow
There is little runtime control flow; the file mainly provides a compact expression that forces a specific optimizer or code-generator path, then relies on post-build scans to validate it.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-options "-maltivec -O0" `; `dg-require-effective-target powerpc_altivec `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-require-effective-target powerpc_altivec `. Key build flags come from `dg-options "-maltivec -O0" `.
