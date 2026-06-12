# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-copysignf-vec.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-copysignf-vec.c` is a runtime AVX regression test for copysignf vec; it executes a small helper and aborts or prints only when the observed result diverges from the expected vector or scalar state.

## Important APIs/Data Structures
Important local macros: CHECK_H, TEST.

## Control Flow
Runtime flow is concentrated in one small test wrapper. The file commonly renames `TEST` or `main`, includes a shared implementation, then routes execution through `avx-check.h` so CPUID and OSXSAVE gating happen before assertions.

## Dependencies
Includes: "sse-copysignf-vec.c". Compiler options under test: "-O2 -ftree-vectorize -mavx -mtune=generic". Effective-target gates: avx.

## Integration Points
The file composes with sibling tests or helpers via textual inclusion of sse-copysignf-vec.c.

## Risks
Runtime cases can silently skip on hosts without AVX, OSXSAVE, or the feature-specific CPUID bit, so regressions may hide on underprovisioned test machines. Textual inclusion couples this file to helper implementation details, so refactors in the included source can change behavior without editing the wrapper.

## Test/Build Signals
`dg-do` modes: run. `dg-require-effective-target` gates: avx. `dg-options`: "-O2 -ftree-vectorize -mavx -mtune=generic". No explicit assembler matcher is present; success is driven by compile/run completion and any in-test `abort`/printf logic.
