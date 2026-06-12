# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-2.c` is a compile-focused AVX/i386 testsuite case for 2; it mainly validates that GCC accepts the source under the specified ISA flags and emits or avoids specific instructions.

## Important APIs/Data Structures
Key vector/scalar types: __m128i, __m256d, __m256, __m128d, __m128, __m256i, __m64. Important local macros: extern, __inline.

## Control Flow
Control flow is minimal; the testsuite signal comes from successful compilation under the declared target options.

## Dependencies
Includes: <mm_malloc.h>, <wmmintrin.h>, <immintrin.h>, <ammintrin.h>, <mm3dnow.h>. Compiler options under test: "-O0 -Werror-implicit-function-declaration -march=k8 -m3dnow -mavx -mavx2 -msse4a -maes -mpclmul -mmovrs". Additional dg option hooks: bind_pic_locally.

## Integration Points
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-2.c` integrates primarily through DejaGnu directives rather than cross-file call graphs.

## Risks
The test is optimization-sensitive because it intentionally compiles at `-O0`, which exercises a different intrinsic expansion path than most optimized codegen tests.

## Test/Build Signals
`dg-do` modes: compile. `dg-options`: "-O0 -Werror-implicit-function-declaration -march=k8 -m3dnow -mavx -mavx2 -msse4a -maes -mpclmul -mmovrs". No explicit assembler matcher is present; success is driven by compile/run completion and any in-test `abort`/printf logic.
