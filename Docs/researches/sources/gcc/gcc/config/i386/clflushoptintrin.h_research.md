# Research: sources/gcc/gcc/config/i386/clflushoptintrin.h

## Purpose
Provides the intrinsic wrapper for the `CLFLUSHOPT` cache-line flush instruction.

## Important APIs/Data Structures
- `_mm_clflushopt(void *)`
- Builtin `__builtin_ia32_clflushopt`
- Target gate: `clflushopt`

## Control Flow
The header conditionally enables the instruction set, defines one inline wrapper, and restores target options if it had to push them.

## Dependencies
Requires `<x86gprintrin.h>` and backend support for the `clflushopt` builtin.

## Integration Points
This header gives C/C++ code a standard intrinsic spelling for optimized cache-line writeback+invalidate behavior. It commonly appears beside persistence or low-level cache-control code.

## Risks
Ordering and persistence guarantees come from surrounding fence protocols, not from this wrapper. Callers can easily assume stronger semantics than the instruction actually provides.

## Test/Build Signals
Compile tests should confirm the wrapper is available only under the proper target feature. Assembly checks should show `clflushopt` rather than fallback calls or inline assembly fragments.
