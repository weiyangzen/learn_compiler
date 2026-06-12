# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512-binop-not-2.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512-binop-not-2.h` is a shared helper header for AVX-512 GCC i386 tests. It centralizes harness code, macros, or templated helpers used by neighboring cases around binop not 2.

## Important APIs/Data Structures
- Defined functions: `foo`.
- Preprocessor macros: `PASTER2`, `PASTER3`, `OP`, `DUP`.

## Control Flow
The header has no standalone execution path. Its macros and helper declarations are expanded inside companion test sources, where GCC then compiles or runs the instantiated helper bodies.

## Dependencies
Included headers: `<immintrin.h>`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX-512.

## Risks
The main risk is semantic drift between the intended x86 lowering and the specific textual expectations embedded in the file.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- No embedded `dg-final` assertions; the signal is successful compile or run completion.
