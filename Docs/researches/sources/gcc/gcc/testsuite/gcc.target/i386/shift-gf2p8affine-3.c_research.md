# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shift-gf2p8affine-3.c

## Purpose
This compile-only test stresses the same GFNI affine recognition as the simpler shift test, but inside predicated dataflow that mixes `|`, `^`, conditional selection, and byte rotates.

## Important APIs/Data Structures
The file defines six loop kernels over `restrict` byte arrays and inline helpers `rol8` and `ror8`. The constant `N=5` drives all transforms. `restrict` matters because it gives the vectorizer stronger aliasing guarantees.

## Control Flow
Every loop reads `a[i]`, `b[i]`, and `c[i]`. It conditionally updates `a[i]` with one expression when `c[i]` is nonzero and another when `c[i]` is zero. GCC is expected to recognize six affine forms and emit six `vgf2p8affineqb` instructions.

## Dependencies
The file is standalone but depends heavily on x86 vectorization and GFNI backend combines.

## Integration Points
It is tied to the testsuite through compile-only directives and an exact assembler count. The comment notes it is derived from a real-world testcase, so it covers a prior vectorizer/backend corner case.

## Risks
Because the source mutates `a[i]` twice per iteration, optimization order changes can affect whether the intended pattern survives to instruction selection. Exact instruction counts may drift with backend evolution.

## Test/Build Signals
Success means compiling with GFNI plus AVX-512BW/F and seeing six `vgf2p8affineqb` matches in assembly.
