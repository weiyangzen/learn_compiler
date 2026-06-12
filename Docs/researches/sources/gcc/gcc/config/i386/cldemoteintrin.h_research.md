# Research: sources/gcc/gcc/config/i386/cldemoteintrin.h

## Purpose
Defines the intrinsic wrapper for the `CLDEMOTE` cache-line demotion instruction.

## Important APIs/Data Structures
- `_cldemote(void *)`
- Feature gate: `#pragma GCC target("cldemote")`
- Builtin `__builtin_ia32_cldemote`

## Control Flow
If `__CLDEMOTE__` is not active, the header temporarily enables it. The single intrinsic is a one-line inline wrapper that forwards the pointer argument to the builtin.

## Dependencies
Requires `<x86gprintrin.h>` and backend support for the `cldemote` builtin.

## Integration Points
Used by low-level performance tuning code that wants to demote cache residency without inline assembly. It fits the same scalar-intrinsic pattern as other cache-management headers.

## Risks
Semantics are microarchitecture-specific and performance-oriented; misuse can hurt locality instead of helping it. There is no type-level indication about cache-line alignment or memory object lifetime.

## Test/Build Signals
Compile coverage is minimal but should verify header inclusion and target gating. Assembly tests should confirm `cldemote` emission when enabled.
