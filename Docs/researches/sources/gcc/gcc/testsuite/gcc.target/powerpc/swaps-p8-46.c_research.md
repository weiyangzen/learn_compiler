# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/swaps-p8-46.c

## Purpose
Acts as a power8 swap-optimization regression test for `swaps-p8-46.c`, with the source comment emphasizing: PR84033.  Extracted from xmmintrin.h but with a pointer param to.

## Important APIs/Data Structures
Key builtins/intrinsics: `__vector`, `_mm_movemask_ps`, `__builtin_vec_vbpermq`, `__builtin_abort`. Defined entry points/helpers: `_mm_movemask_ps`, `main`.

## Control Flow
Execution centers on `main`, which initializes test inputs, invokes the builtin or helper under test, and aborts on the first mismatch.

## Dependencies
DejaGnu directives constrain execution/compilation via `dg-require-effective-target p8vector_hw `; `dg-options "-mdejagnu-cpu=power8 -mvsx -O2 " `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate. Runtime variants integrate with the DejaGnu executor through `abort()`, turning any semantic mismatch into a test failure.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-require-effective-target p8vector_hw `. Key build flags come from `dg-options "-mdejagnu-cpu=power8 -mvsx -O2 " `. Success at runtime means the process returns normally without hitting `abort()`.
