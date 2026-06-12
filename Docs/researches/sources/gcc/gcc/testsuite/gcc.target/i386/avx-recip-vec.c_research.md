# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-recip-vec.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-recip-vec.c` is a runtime AVX regression test for recip vec; it executes a small helper and aborts or prints only when the observed result diverges from the expected vector or scalar state.

## Important APIs/Data Structures
Important local macros: CHECK_H, TEST.

## Control Flow
Runtime flow is concentrated in one small test wrapper. The file commonly renames `TEST` or `main`, includes a shared implementation, then routes execution through `avx-check.h` so CPUID and OSXSAVE gating happen before assertions.

## Dependencies
Includes: "sse-recip-vec.c". Compiler options under test: "-O2 -ffast-math -ftree-vectorize -mavx -mfpmath=sse -mrecip". Effective-target gates: avx.

## Integration Points
The file composes with sibling tests or helpers via textual inclusion of sse-recip-vec.c.

## Risks
Runtime cases can silently skip on hosts without AVX, OSXSAVE, or the feature-specific CPUID bit, so regressions may hide on underprovisioned test machines. Textual inclusion couples this file to helper implementation details, so refactors in the included source can change behavior without editing the wrapper.

## Test/Build Signals
`dg-do` modes: run. `dg-require-effective-target` gates: avx. `dg-options`: "-O2 -ffast-math -ftree-vectorize -mavx -mfpmath=sse -mrecip". No explicit assembler matcher is present; success is driven by compile/run completion and any in-test `abort`/printf logic.
