# Research: sources/gcc/gcc/m2/pge-boot/GSysStorage.cc

## Purpose
This file implements the low-level heap allocation policy for the bootstrap runtime. It wraps libc allocation routines, optional zeroing on deallocation, and optional debug tracing around memory operations.

## Important APIs/Data Structures
The exports are `SysStorage_ALLOCATE`, `SysStorage_DEALLOCATE`, `SysStorage_REALLOCATE`, `SysStorage_Available`, and `SysStorage_Init`. Module state includes `callno`, `zero`, and `trace`, with compile-time feature toggles `enableDeallocation`, `enableZero`, and `enableTrace`.

## Control Flow
Allocate calls `libc_malloc` and halts through `Debug_Halt` on failure. Deallocate optionally zeros the block with `libc_memset`, optionally logs the event, frees memory when deallocation is enabled, and always nulls the caller’s pointer; reallocate either delegates to allocate for null pointers or calls `libc_realloc` and halts on failure; availability probes by attempting a temporary allocation and freeing it if successful.

## Dependencies
The file depends on `Glibc.h` for all memory and environment calls, `GDebug.h` for fatal diagnostics, and `GSYSTEM.h` for runtime conventions. Environment variables `M2DEBUG_SYSSTORAGE_trace` and `M2DEBUG_SYSSTORAGE_zero` are consulted during module init.

## Integration Points
This is the implementation behind both `SysStorage` and the higher-level `Storage` facade. It centralizes allocator behavior for the bootstrap runtime and provides the hook point for future embedded-system customization via `SysStorage_Init`.

## Risks
The tracing and zeroing behavior is partly compile-time disabled, so environment variables may appear supported without actually doing anything if `enableTrace` is false. Zeroing before free assumes the passed size is accurate, and any mismatch there can corrupt memory or hide allocator misuse.

## Test/Build Signals
Tests should verify pointer nulling after deallocation, reallocation from both null and live pointers, availability probing, and the debug/zero environment toggles. Link success depends on the `Glibc` wrapper surface covering the called libc functions.
