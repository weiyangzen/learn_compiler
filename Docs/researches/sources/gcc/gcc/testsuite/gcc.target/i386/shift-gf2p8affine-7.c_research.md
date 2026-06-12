# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shift-gf2p8affine-7.c

## Purpose
This is another include-wrapper variant of `shift-gf2p8affine-2.c`, used to measure GFNI affine code generation under AVX-512VL/BW/F rather than plain AVX.

## Important APIs/Data Structures
The underlying functions, macros, and test arrays are inherited wholesale from `shift-gf2p8affine-2.c`. This wrapper contributes only target options and assembler expectations.

## Control Flow
The compiler sees the shared source body under a stronger feature set than `shift-gf2p8affine-5.c`. After optimization, the testsuite scans the emitted assembly and requires exactly 27 `vgf2p8affineqb` instructions.

## Dependencies
It depends on the shared include file and on AVX-512VL/BW/F-enabled GFNI instruction selection.

## Integration Points
This file is part of a small matrix: `-2.c` checks semantics, while `-5.c`, `-6.c`, and `-7.c` compare code-generation behavior across feature combinations.

## Risks
The exact count can shift if the vectorizer changes its preferred width or epilogue strategy. Since the source is shared, a modification in the included file can break multiple wrappers at once.

## Test/Build Signals
Compile-only success requires exactly 27 `vgf2p8affineqb` matches with the specified AVX-512 and GFNI options.
