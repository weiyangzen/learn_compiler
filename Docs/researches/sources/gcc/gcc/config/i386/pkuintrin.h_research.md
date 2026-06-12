# Research: sources/gcc/gcc/config/i386/pkuintrin.h

## Purpose
This header exposes Protection Key for Userspace (PKU) access intrinsics. It provides wrappers for reading and writing the PKRU register through GCC builtins.

## Important APIs/Data Structures
The public APIs are `_rdpkru_u32` and `_wrpkru`. They are thin wrappers around `__builtin_ia32_rdpkru` and `__builtin_ia32_wrpkru`.

## Control Flow
The header rejects direct inclusion, then conditionally enables the `pku` target feature with `#pragma GCC target("pku")`. There is no additional runtime branching.

## Dependencies
It depends on `x86gprintrin.h`, the `__PKU__` feature macro, and backend builtins for PKRU access. The semantics also rely on OS and CPU support for protection keys.

## Integration Points
This file is one of the scalar security/control intrinsic headers within GCC’s x86 builtin surface. It is consumed through the general-purpose intrinsic umbrella.

## Risks
PKRU manipulation is security-sensitive and environment-dependent, so exposing it through a simple inline API can make misuse easy. Unsupported kernels or CPUs can still cause runtime failures even when compilation succeeds with explicit target enabling.

## Test/Build Signals
Compile tests should verify the wrappers and feature gating. Runtime tests need a PKU-capable environment to validate that reads and writes interact correctly with protection key enforcement.
