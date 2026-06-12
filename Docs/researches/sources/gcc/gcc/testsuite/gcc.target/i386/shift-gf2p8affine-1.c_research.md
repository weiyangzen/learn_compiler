# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shift-gf2p8affine-1.c

## Purpose
This compile-only vectorization test checks whether byte-wise shifts and rotates are recognized as GFNI affine transformations and emitted as `vgf2p8affineqb` instructions under AVX-512VL/BW/F plus `-mgfni`.

## Important APIs/Data Structures
There are no custom data structures. The important pieces are the seven scalar loop kernels operating on `unsigned char` or `signed char` arrays, plus the constant shift amount `N=5`.

## Control Flow
Each function is a straight `for` loop over `len`. The loops implement left shift, right shift, masked left shift, and byte rotates. GCC is expected to vectorize these loops and select GFNI affine instructions for the supported forms. The `dg-final` rule requires exactly seven `vgf2p8affineqb` instances.

## Dependencies
The file is standalone C and depends only on the compiler's vectorizer and x86 backend pattern matching.

## Integration Points
It integrates with GCC's testsuite through compile-only directives and assembler scanning. It is a pattern-recognition regression test rather than a semantic runtime test.

## Risks
Instruction counts are brittle: harmless backend reshaping, changed vectorization width, or different epilogue handling can alter the exact number of matches. The test is also sensitive to the target feature mix.

## Test/Build Signals
Success requires compilation with the given GFNI and AVX-512 options and exactly seven `vgf2p8affineqb` matches in generated assembly.
