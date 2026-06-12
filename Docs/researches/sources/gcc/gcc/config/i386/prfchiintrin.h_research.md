# Research: sources/gcc/gcc/config/i386/prfchiintrin.h

## Purpose
This header exposes instruction-fetch prefetch intrinsics for x86-64 targets. It is a small implementation header that must be reached through `x86gprintrin.h`, not included directly.

## Important APIs/Data Structures
The public APIs are `_m_prefetchit0` and `_m_prefetchit1`, which map to instruction-prefetch hints. There are no custom data structures; the file only operates on raw pointers and builtin hint constants.

## Control Flow
The control flow is entirely compile-time. The header rejects direct inclusion, limits the interface to `__x86_64__`, enables `prefetchi` temporarily with `#pragma GCC target("prefetchi")` when needed, and switches between inline wrappers and macro spellings based on `__OPTIMIZE__`.

## Dependencies
It depends on `_X86GPRINTRIN_H_INCLUDED` for inclusion order, on `__PREFETCHI__` and `__x86_64__` feature macros, and on the backend builtin `__builtin_ia32_prefetchi`.

## Integration Points
This file extends the low-level x86 general-purpose intrinsic surface with instruction-cache prefetch operations. It plugs into the same builtin-lowering path used by other scalar intrinsic headers.

## Risks
The x86-64-only guard is central; removing or weakening it would expose APIs on unsupported configurations. The optimized versus macro split is also important because immediate-like hint encoding must remain easy for the compiler to fold.

## Test/Build Signals
Useful signals are compile tests that verify direct inclusion fails, x86-64 builds see the APIs, non-x86-64 builds do not, and both optimized and non-optimized compilations accept the wrappers.
