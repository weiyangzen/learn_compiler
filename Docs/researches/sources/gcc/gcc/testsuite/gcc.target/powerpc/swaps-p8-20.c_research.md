# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-p8-20.c

## Purpose
Acts as a power8 swap-optimization regression test for `swaps-p8-20.c`, with the source comment emphasizing: The expansion for vector character multiply introduces a vperm operation..

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_all_eq`. Defined entry points/helpers: `main`. Notable file-scope data: `r = v * i;` Headers directly named by the file: `altivec.h`.

## Control Flow
Execution centers on `main`, which initializes test inputs, invokes the builtin or helper under test, and aborts on the first mismatch.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-do run `; `dg-require-effective-target vmx_hw `; `dg-options "-O2 -mdejagnu-cpu=power8 -maltivec" `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate. Runtime variants integrate with the DejaGnu executor through `abort()`, turning any semantic mismatch into a test failure.

## Risks
Runtime checks usually compare exact lane values, so endianness, vector ABI, or builtin semantics changes surface immediately.

## Test/Build Signals
Harness mode/target gating: `dg-do run `; `dg-require-effective-target vmx_hw `. Key build flags come from `dg-options "-O2 -mdejagnu-cpu=power8 -maltivec" `. Success at runtime means the process returns normally without hitting `abort()`.
