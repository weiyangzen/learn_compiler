# Research: sources/gcc/libgcc/config/aarch64/sync-cache.c

## Purpose
This file implements `__aarch64_sync_cache_range`, a target-specific instruction/data cache synchronization routine used after generating or modifying executable code.

## Important APIs/Data Structures
The single API is `void __aarch64_sync_cache_range(const void *base, const void *end)`. Important state is the cached `CTR_EL0` value, from which the function derives line sizes and the IDC/DIC feature bits.

## Control Flow
On first call it reads `CTR_EL0` and caches the result. It computes dcache and icache line sizes, conditionally performs `dc cvau` over the range if IDC says data-cache cleaning is required, executes `dsb ish`, conditionally performs `ic ivau` over the range if DIC says instruction-cache invalidation is required, and finishes with `isb`.

## Dependencies
It depends on AArch64 system-register access and cache-maintenance instructions.

## Integration Points
This is a general code-generation support helper that complements the AArch64 heap trampoline implementation and any other runtime that needs coherent self-modifying code.

## Risks
The file caches `CTR_EL0` globally and assumes it is stable for the process lifetime. It also assumes callers pass a half-open `[base,end)` range and that executing these maintenance operations is permitted in the target environment.

## Test/Build Signals
Build success is straightforward. Runtime signals are modified code becoming executable without stale instructions, especially for nested-function trampolines or JIT-like paths.
