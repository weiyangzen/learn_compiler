# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-1.c` is a compile-focused AVX/i386 testsuite case for 1; it mainly validates that GCC accepts the source under the specified ISA flags and emits or avoids specific instructions.

## Important APIs/Data Structures
Direct GCC builtin usage: __builtin_ia32_extrqi, __builtin_ia32_insertqi, __builtin_ia32_blendpd256, __builtin_ia32_blendps256, __builtin_ia32_dpps256, __builtin_ia32_shufpd256, __builtin_ia32_shufps256, __builtin_ia32_cmpsd, and 801 more. Important local macros: extern, __inline.

## Control Flow
Control flow is minimal; the testsuite signal comes from successful compilation under the declared target options.

## Dependencies
Includes: <mm_malloc.h>, <wmmintrin.h>, <immintrin.h>, <mm3dnow.h>. Compiler options under test: "-O2 -Werror-implicit-function-declaration -march=k8 -m3dnow -mavx -mavx2 -maes -mpclmul -mgfni -mprefetchi -mavx10.2 -mmovrs". Additional dg option hooks: bind_pic_locally.

## Integration Points
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-1.c` integrates primarily through DejaGnu directives rather than cross-file call graphs.

## Risks
The main risk is backend drift: intrinsic lowering, immediate handling, or instruction selection may change while the test still assumes one narrow encoding pattern.

## Test/Build Signals
`dg-do` modes: compile. `dg-options`: "-O2 -Werror-implicit-function-declaration -march=k8 -m3dnow -mavx -mavx2 -maes -mpclmul -mgfni -mprefetchi -mavx10.2 -mmovrs". No explicit assembler matcher is present; success is driven by compile/run completion and any in-test `abort`/printf logic.
