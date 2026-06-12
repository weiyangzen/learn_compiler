# Research: sources/gcc/gcc/config/i386/popcntintrin.h

## Purpose
This header exposes POPCNT intrinsics for counting set bits in 32-bit and, on x86-64, 64-bit values.

## Important APIs/Data Structures
The exported APIs are `_mm_popcnt_u32` and `_mm_popcnt_u64`. They wrap `__builtin_popcount` and `__builtin_popcountll` rather than custom data structures or asm fragments.

## Control Flow
The header conditionally enables the `popcnt` target feature if `__POPCNT__` is not already active. The 64-bit overload is only defined when `__x86_64__` is present.

## Dependencies
It depends on the `__POPCNT__` feature macro and standard GCC bit-count builtins. The interface is otherwise self-contained.

## Integration Points
This file provides one of the simplest x86 scalar intrinsic slices and is commonly used with other GPR-oriented headers. It complements the related `ia32intrin.h` helper `__popcntd`.

## Risks
Because the implementation uses generic builtins, the main risk is feature-gating correctness rather than algorithmic complexity. The distinction between this public Intel-style API and other count-bit helpers must remain consistent for compatibility.

## Test/Build Signals
Compile tests should confirm the functions are visible only with the correct target support and width conditions. Runtime tests should validate edge cases like zero, all-bits-set, and high-bit-only inputs.
