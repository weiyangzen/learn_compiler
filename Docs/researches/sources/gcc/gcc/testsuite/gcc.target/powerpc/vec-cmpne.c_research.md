# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-cmpne.c

## Purpose
Acts as a vector compare-not-equal regression test for `vec-cmpne.c`, with the source comment emphasizing: Test that the vec_cmpne builtin generates the expected Altivec.

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_cmpne`. Headers directly named by the file: `vec-cmpne.h`.

## Control Flow
Macro-expanded helper functions drive the test: initialization fills arrays, vector loops apply the builtin across many elements, and verification walks the results for exact equality.

## Dependencies
Source-level dependencies come from `vec-cmpne.h`. DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-maltivec -O2" `; `dg-require-effective-target powerpc_altivec `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `; `dg-require-effective-target powerpc_altivec `. Key build flags come from `dg-options "-maltivec -O2" `.
