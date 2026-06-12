# Research: sources/gcc/gcc/config/i386/rdseedintrin.h

## Purpose
This header exposes RDSEED intrinsics for retrieving hardware-generated random seed values. It is part of the x86 GPR intrinsic family and must be included through `x86gprintrin.h`.

## Important APIs/Data Structures
The exported APIs are `_rdseed16_step`, `_rdseed32_step`, and `_rdseed64_step` on x86-64. Each API writes through a caller-provided pointer and returns an integer status result from the corresponding builtin.

## Control Flow
Compile-time guards reject direct inclusion and temporarily enable the `rdseed` target feature when `__RDSEED__` is not already active. Within that scope the file defines 16-bit and 32-bit wrappers, then conditionally adds the 64-bit wrapper for `__x86_64__`.

## Dependencies
The header depends on `_X86GPRINTRIN_H_INCLUDED`, on feature macros `__RDSEED__` and `__x86_64__`, and on the builtins `__builtin_ia32_rdseed_hi_step`, `__builtin_ia32_rdseed_si_step`, and `__builtin_ia32_rdseed_di_step`.

## Integration Points
This file integrates with GCC's hardware-random builtin machinery and exposes that capability to user code via the x86 intrinsic headers. It sits alongside other scalar instruction wrappers such as `pkuintrin.h` and `serializeintrin.h`.

## Risks
The pointer-based API means callers depend on exact signatures and status semantics. Feature gating is also critical because these instructions are not universally available and must not leak into unsupported code paths.

## Test/Build Signals
Useful signals are compile tests for inclusion order and 32-bit versus 64-bit API visibility, plus execution tests on supported hardware to confirm status-return behavior and value storage.
