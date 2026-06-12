# Research: sources/ccache/src/ccache/util/cpu.cpp

## Purpose
Implements runtime CPU feature detection for AVX2 support.

## Important APIs/data structures
The exported function is `util::cpu_supports_avx2()`.

## Control flow
The function issues `CPUID` leaf 7/subleaf 0 using the best available mechanism for the compiler/platform, then tests bit 5 of `EBX` to detect AVX2. Unsupported architectures fall back to reporting no support.

## Dependencies
Depends on compiler intrinsics or inline assembly depending on platform macros.

## Integration points
Any performance-sensitive code that wants optional AVX2 acceleration can query this helper before dispatching to specialized routines.

## Risks
The helper only checks CPUID availability of AVX2, not full OS state-management requirements for AVX register use. That may be sufficient for current callers, but it is narrower than a complete SIMD readiness check.

## Test/build signals
Cross-platform conditional code here is mostly validated by successful builds on each compiler/architecture combination plus targeted runtime feature tests on x86_64 hardware.
