# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-cmpne-runnable.c

## Purpose
Acts as a vector compare-not-equal regression test for `vec-cmpne-runnable.c`, with the source comment emphasizing: Test that the vec_cmpne builtin works as expected..

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_cmpne`. Defined entry points/helpers: `main`. Headers directly named by the file: `vec-cmpne.h`.

## Control Flow
Macro-expanded helper functions drive the test: initialization fills arrays, vector loops apply the builtin across many elements, and verification walks the results for exact equality.

## Dependencies
Source-level dependencies come from `vec-cmpne.h`. DejaGnu directives constrain execution/compilation via `dg-do run `; `dg-require-effective-target vmx_hw `; `dg-options "-maltivec -O2 " `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-do run `; `dg-require-effective-target vmx_hw `. Key build flags come from `dg-options "-maltivec -O2 " `.
