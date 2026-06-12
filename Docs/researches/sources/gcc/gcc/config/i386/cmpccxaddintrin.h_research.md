# Research: sources/gcc/gcc/config/i386/cmpccxaddintrin.h

## Purpose
Defines x86-64 intrinsics for the CMPccXADD instruction family, which performs a compare-on-flags-controlled memory update and returns the original value.

## Important APIs/Data Structures
- Enum `_CMPCCX_ENUM` for all condition-code selectors
- `_cmpccxadd_epi32`
- `_cmpccxadd_epi64`
- Builtins `__builtin_ia32_cmpccxadd` and `__builtin_ia32_cmpccxadd64`

## Control Flow
The header is only active on `__x86_64__`. It conditionally enables the `cmpccxadd` target, defines the condition-code enum, and then exposes either inline wrappers or macro fallbacks depending on `__OPTIMIZE__`.

## Dependencies
Requires inclusion through `<x86gprintrin.h>` and backend builtin support for the CMPccXADD instructions.

## Integration Points
This file bridges low-level lock-free or synchronization-style code to a newer x86 instruction without requiring inline assembly. The enum is part of the public API contract and must stay aligned with backend condition encoding.

## Risks
The operation combines memory side effects with condition-code semantics, so misuse can be subtle. Because the API is x86-64-only, portable wrappers must handle missing definitions on 32-bit targets.

## Test/Build Signals
Compile tests should cover all enum values at least structurally and verify 32-bit builds do not expose the API. Assembly checks should confirm CMPccXADD instruction emission.
