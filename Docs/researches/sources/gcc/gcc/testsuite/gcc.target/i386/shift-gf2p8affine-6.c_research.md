# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shift-gf2p8affine-6.c

## Purpose
This wrapper reuses `shift-gf2p8affine-2.c` to assert the opposite code-generation boundary from the AVX-enabled variants: with `-mgfni` alone, GCC should not emit any `vgf2p8affineqb`.

## Important APIs/Data Structures
All real functions come from the included `shift-gf2p8affine-2.c` body. This file contributes only directives and the zero-count assembly expectation.

## Control Flow
During preprocessing, the shared shift/rotate test body is inserted. GCC compiles it with `-O3 -mgfni` but without AVX or AVX-512 vector feature flags. The final scan requires zero matches for `vgf2p8affineqb`.

## Dependencies
The dependency surface is the included source plus the x86 backend's feature gating for GFNI vector forms.

## Integration Points
It functions as a negative regression test for instruction selection. Combined with `-5.c` and `-7.c`, it documents which feature combinations are supposed to enable the GFNI affine lowering.

## Risks
Because the body still contains vectorizable loops, future backend changes could begin emitting the instruction unexpectedly and break the intended baseline. The test says nothing about semantic correctness, only absence of a specific mnemonic.

## Test/Build Signals
Compile-only success requires the assembly to contain zero `vgf2p8affineqb` instructions.
