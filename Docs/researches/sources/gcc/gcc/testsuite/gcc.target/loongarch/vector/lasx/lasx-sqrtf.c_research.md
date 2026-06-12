# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-sqrtf.c

## Purpose
This file ensures that ordinary square root operations on float vectors remain exact `xvfsqrt.s` operations even when reciprocal math support is enabled, because unsafe math optimizations are explicitly disabled.

## Important APIs/Data Structures
- Arrays `a[8]`, `b[8]`, `c[8]`.
- External declaration `sqrtf(float)`.
- Three kernels mirror `lasx-recip-sqrtf.c`: divide by sqrt, sqrt of division, and direct sqrt.

## Control Flow
Each `foo*` function loops over 8 floats. The optimizer may vectorize them, but it must not substitute reciprocal-square-root estimates because `-fno-unsafe-math-optimizations` blocks that transform.

## Dependencies
- `-O2 -ffast-math -fno-unsafe-math-optimizations -mrecip -mlasx -mfrecipe`.
- GCC vector math lowering and LASX backend support.

## Integration Points
- Serves as the policy fence opposite `lasx-recip-sqrtf.c`.
- Validates that exact sqrt lowering and approximate rsqrt lowering are separated by math-safety flags.

## Risks
- The file checks mnemonic class and count, not value correctness.
- Count-based scans can fail if the optimizer restructures loops while keeping semantics.

## Test/Build Signals
- Requires `xvfsqrt.s` exactly three times.
- Explicitly rejects `xvfrsqrte.s`.
