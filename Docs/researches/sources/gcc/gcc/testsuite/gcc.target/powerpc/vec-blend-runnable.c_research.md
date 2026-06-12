# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-blend-runnable.c

## Purpose
Acts as a vector blend runtime builtin test for `vec-blend-runnable.c`, with the source comment emphasizing: Vector blend.

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_blendv`, `vec_all_eq`. Defined entry points/helpers: `main`. Important macros/templates: `DEBUG`. Headers directly named by the file: `altivec.h`, `stdio.h`.

## Control Flow
Execution centers on `main`, which initializes test inputs, invokes the builtin or helper under test, and aborts on the first mismatch.

## Dependencies
Source-level dependencies come from `altivec.h`, `stdio.h`. DejaGnu directives constrain execution/compilation via `dg-require-effective-target power10_ok `; `dg-options "-mdejagnu-cpu=power10 -save-temps" `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate. Runtime variants integrate with the DejaGnu executor through `abort()`, turning any semantic mismatch into a test failure.

## Risks
Runtime checks usually compare exact lane values, so endianness, vector ABI, or builtin semantics changes surface immediately.

## Test/Build Signals
Harness mode/target gating: `dg-require-effective-target power10_ok `. Key build flags come from `dg-options "-mdejagnu-cpu=power10 -save-temps" `. Success at runtime means the process returns normally without hitting `abort()`.
