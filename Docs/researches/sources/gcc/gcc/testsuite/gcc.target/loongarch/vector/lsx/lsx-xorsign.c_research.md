# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-xorsign.c

## Purpose
This file checks that GCC vectorizes elementwise sign transfer expressed as multiplication by `copysign(1, x)` into LSX logical instructions rather than floating multiply instructions. It is a compile-only optimizer/codegen regression.

## Important APIs/Data Structures
The important functions are `my_xorsign` and `my_xorsignf`, both operating on `restrict` array pointers and a loop trip count. The key APIs are `__builtin_copysign` and `__builtin_copysignf`, with DejaGNU assembler scans looking for `vand.v` and `vxor.v` while banning `vfmul`.

## Control Flow
Each function is a simple counted loop storing `b[i] * copysign(1, c[i])` into `a[i]`. The loop form is intentionally easy for tree vectorization so the backend can expose the xorsign transformation.

## Dependencies
There are no extra headers; the file relies on compiler builtins and the testsuite harness. `dg-options` enable `-O2 -ftree-vectorize -mlsx`, and the `dg-final` directives inspect the produced assembly.

## Integration Points
This file integrates with GCC's vectorizer and the LoongArch LSX backend simultaneously. The front end must preserve the builtin semantics, the vectorizer must recognize the idiom, and the backend must lower the result to logical sign-bit manipulation.

## Risks
The file proves that some LSX logical instructions appear and that `vfmul` does not, but it does not by itself guarantee full semantic correctness for all floating corner cases. That gap is covered partly by the runtime companion `lsx-xorsign-run.c`.

## Test/Build Signals
The build signal is compile-only. The assembler must contain `vand.v` and `vxor.v`, and must not contain `vfmul`.
