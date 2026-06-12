# Research: sources/gcc/gcc/config/i386/movdirintrin.h

## Purpose
This header exposes MOVDIRI and MOVDIR64B direct-store intrinsics for x86. It is an implementation header included through `x86gprintrin.h`.

## Important APIs/Data Structures
The exported functions are `_directstoreu_u32`, `_directstoreu_u64`, and `_movdir64b`. They are thin wrappers around `__builtin_ia32_directstoreu_u32`, `__builtin_ia32_directstoreu_u64`, and `__builtin_ia32_movdir64b`.

## Control Flow
The header rejects direct inclusion, then enters one target-enabling block for `movdiri` and a second for `movdir64b`. The 64-bit scalar direct-store helper only exists under `__x86_64__`.

## Dependencies
It depends on `x86gprintrin.h`, feature macros `__MOVDIRI__` and `__MOVDIR64B__`, and the corresponding backend builtins. Pointer casting to the builtin operand types is handled locally.

## Integration Points
This file adds a small instruction-family slice to GCC’s general-purpose intrinsic surface. It complements other scalar instruction wrappers that are grouped under the x86 GPR intrinsic umbrella.

## Risks
The two-feature split is easy to misuse because MOVDIRI and MOVDIR64B are exposed separately. These operations are also strongly hardware-dependent and can fail at runtime on unsupported processors despite compiling cleanly under explicit target pragmas.

## Test/Build Signals
Relevant signals are compile tests for inclusion discipline, 32/64-bit signature visibility, and independent `movdiri` versus `movdir64b` enablement. Runtime tests need supported hardware to validate actual memory-store semantics.
