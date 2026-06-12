# Research: sources/gcc/gcc/m2/mc-boot/GSysStorage.cc

## Purpose
This generated implementation provides heap allocation, deallocation, reallocation, and availability probing for system-level GNU Modula-2 runtime code. It wraps libc memory calls with optional tracing, optional zeroing-before-free, and fatal out-of-memory handling.

## Important APIs/Data Structures
The exported APIs are `SysStorage_ALLOCATE`, `SysStorage_DEALLOCATE`, `SysStorage_REALLOCATE`, `SysStorage_Available`, and `SysStorage_Init`. File-local state includes `callno`, `zero`, and `trace`, driven by compile-time booleans `enableDeallocation`, `enableZero`, and `enableTrace`. The interface uses `void **` so callers pass storage slots by reference and receive pointer resets on free.

## Control Flow
`SysStorage_ALLOCATE` calls `libc_malloc`, halting through `Debug_Halt` on failure. `SysStorage_DEALLOCATE` optionally logs, optionally zeroes the buffer with `libc_memset`, conditionally frees it, and always nulls the caller's pointer. `SysStorage_REALLOCATE` falls back to `ALLOCATE` on null input or uses `libc_realloc` otherwise, again halting on allocation failure. `SysStorage_Available` performs a speculative `malloc`/`free` pair to answer capacity questions. `_M2_SysStorage_init` initializes counters and reads environment variables for tracing/zeroing if those features were compiled in.

## Dependencies
The file depends on `Glibc.h` for wrapped libc calls, `GDebug.h` for `Debug_Halt`, and `GSYSTEM.h` for runtime compatibility. Standard GCC headers `config.h` and `system.h` provide the build environment.

## Integration Points
This module is a central allocator wrapper for runtime components generated from Modula-2 sources. Its C-linkage exports and module init/fini hooks fit the same `mc-boot` runtime lifecycle as neighboring units. Environment variables `M2DEBUG_SYSSTORAGE_trace` and `M2DEBUG_SYSSTORAGE_zero` act as external control points when the corresponding compile-time flags are enabled.

## Risks
Out-of-memory is handled by immediate halt rather than recoverable error propagation, so callers cannot gracefully degrade. `SysStorage_Available` can return true even though a later allocation fails under fragmentation or race conditions. The API trusts the caller-supplied `size` during zeroing and deallocation; a mismatched size can cause memory corruption or incomplete scrubbing. Trace formatting uses raw pointer values and may not be portable across all pointer-width configurations.

## Test/Build Signals
The file is auto-generated from `SysStorage.mod`, which means hand edits would be non-authoritative. Build-time constants currently set tracing off and zeroing/deallocation on, so normal builds will free memory and allow opt-in zeroing via environment variable but will not emit allocation logs. No file-local tests exist; the strongest runtime signals are `Debug_Halt` on allocation failures and the standardized `_M2_SysStorage_init/_fini` hooks.
