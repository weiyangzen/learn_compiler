# Research: sources/gcc/gcc/testsuite/gcc.target/arm/ftest-support.h

## Purpose
This file acts as a shared helper/header used by neighboring tests.

## Important APIs/Data Structures
Compiler/runtime builtins or ABI hooks touched here: __ARM_ARCH, __ARM_ARCH_ISA_ARM, __ARM_ARCH_ISA_THUMB, __ARM_ARCH_PROFILE, __ARM_FEATURE_UNALIGNED, __ARM_FEATURE_LDREX, __ARM_FEATURE_CLZ, __ARM_FEATURE_DSP, __ARM_FEATURE_SIMD32, __ARM_FEATURE_QBIT, __ARM_FEATURE_SAT.

## Control Flow
The source is intentionally small; the meaningful flow is the compile/assemble/link pipeline plus the dejagnu validation phase.

## Dependencies
Dependencies are mostly implicit through GCC testsuite machinery and the target options selected by surrounding tests.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
The file is intentionally narrow, so it validates a specific regression signature rather than providing broad functional coverage.

## Test/Build Signals
This file is a shared helper and does not carry its own dejagnu directives; signals come from the tests that include it.
