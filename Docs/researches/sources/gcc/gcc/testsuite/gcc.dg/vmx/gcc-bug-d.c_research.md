# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-d.c

## Purpose
- Combines ordinary function definitions, a vector-returning extern declaration, a local vector literal, and function-pointer assignments in one small source.
- The regression target is coexistence of these constructs in the presence of AltiVec types.

## Important APIs and Data Structures
- Local `input` is a `vector unsigned char` literal, `result` receives the value returned by `permute_128`, and `p`/`q` are function pointers assigned from `f` and `g`.
- The vector-facing API surface is the extern declaration `permute_128(vector unsigned char)`.

## Control Flow
- `foo()` builds one vector input, calls the extern vector function, and then assigns two function pointers.
- The return value `result` is intentionally unused afterward, emphasizing type and declaration interaction instead of algorithm behavior.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This source integrates with vector-return prototypes, local vector temporaries, and unrelated scalar function-pointer bookkeeping in the same scope.
- It is representative of front-end bug reproducers where seemingly unrelated declarations used to trigger ICEs or type confusion.

## Risks
- The file does not validate the permutation result or the function pointers at runtime.
- Its usefulness is mainly that the unusual declaration mix compiles cleanly.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- The file is an explicit compile-only regression case.
- GCC testsuite directives mark this translation unit as a compile-only regression.
