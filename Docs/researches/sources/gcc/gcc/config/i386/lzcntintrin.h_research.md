# Research: sources/gcc/gcc/config/i386/lzcntintrin.h

## Purpose
This header exposes leading-zero-count intrinsics for x86 targets. It is an implementation header included through `x86gprintrin.h`, with wrappers for 16-bit, 32-bit, and optionally 64-bit LZCNT instructions.

## Important APIs/Data Structures
The key entry points are `__lzcnt16`, `__lzcnt32`, `_lzcnt_u32`, `__lzcnt64`, and `_lzcnt_u64`. There are no custom data structures; the interface is purely scalar builtin wrappers.

## Control Flow
The header first rejects direct inclusion, then conditionally enables the `lzcnt` target feature with `#pragma GCC target("lzcnt")`. Visibility of the 64-bit wrappers is gated by `__x86_64__`.

## Dependencies
It depends on `x86gprintrin.h`, the `__LZCNT__` feature macro, and GCC builtins like `__builtin_ia32_lzcnt_u32`. The public names also rely on x86 ABI width to decide whether 64-bit helpers exist.

## Integration Points
This file contributes one small instruction-family slice to GCC’s scalar x86 intrinsic surface. It integrates directly with backend builtin support and with umbrella headers that expose general-purpose intrinsics.

## Risks
LZCNT has opcode overlap history with older BSR-related behavior on unsupported processors, so feature gating must stay correct to avoid runtime illegal instructions or semantic confusion. The duplicate `__lzcnt*` and `_lzcnt_u*` naming also means compatibility expectations matter.

## Test/Build Signals
Compile tests should verify inclusion through the correct umbrella header, feature-pragma behavior, and 64-bit conditional exposure. Runtime tests should confirm zero-input and full-width edge cases on hardware that supports LZCNT.
