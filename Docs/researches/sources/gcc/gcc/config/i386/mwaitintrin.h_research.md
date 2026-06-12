# Research: sources/gcc/gcc/config/i386/mwaitintrin.h

## Purpose
This header exposes MONITOR and MWAIT intrinsics through inline wrappers. It provides the basic memory-monitoring wait primitives for x86 targets with `mwait` support.

## Important APIs/Data Structures
The public APIs are `_mm_monitor` and `_mm_mwait`. They directly wrap `__builtin_ia32_monitor` and `__builtin_ia32_mwait` and do not define custom data structures.

## Control Flow
If `__MWAIT__` is not already enabled, the header temporarily pushes `#pragma GCC target("mwait")`, defines the wrappers, and then restores the previous target state. There is no runtime branching in the wrappers themselves.

## Dependencies
It depends on GCC builtins for MONITOR/MWAIT and on the `__MWAIT__` feature macro. Other intrinsic headers, especially `pmmintrin.h`, may include this one.

## Integration Points
This file serves both as a standalone intrinsic header and as a dependency of SSE3-era umbrella headers. It is part of GCC’s broader x86 intrinsic library, but it focuses on power/wait primitives rather than vector math.

## Risks
MONITOR/MWAIT availability is hardware- and privilege-sensitive, so compile-time enablement does not guarantee safe runtime use. Because `pmmintrin.h` includes it, regressions here can affect broader intrinsic inclusion paths.

## Test/Build Signals
Compile tests should verify `_mm_monitor` and `_mm_mwait` visibility and the target pragma behavior. Runtime tests must run in environments where the instructions are legal and meaningful.
