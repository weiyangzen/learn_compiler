# Research: sources/cmake/Utilities/cmlibuv/src/unix/sysinfo-memory.c

## Purpose
Provides `uv_get_free_memory()` and `uv_get_total_memory()` using Linux `sysinfo()` data.

## Important APIs/Data Structures
- `uv_get_free_memory()` maps `info.freeram * info.mem_unit`.
- `uv_get_total_memory()` maps `info.totalram * info.mem_unit`.
- Both functions use `uint64_t` outputs to normalize kernel-reported values into libuv's byte-based API.

## Control Flow
- Each function calls `sysinfo(&info)`.
- On success converts the requested field to bytes and returns it.
- On failure returns `0`, treating "unsupported/failure" and "real zero" as indistinguishable.

## Dependencies
- `<sys/sysinfo.h>`.
- libuv public/system-info API declarations.

## Integration Points
- Fulfills part of libuv's platform abstraction for memory reporting, often complemented by separate constrained/available memory implementations elsewhere.
- Used by generic consumers that expect byte counts without platform-specific handling.

## Risks
- Silent `0` on failure can mask operational issues.
- These functions expose raw free/total memory only; available or constrained memory requires other platform files.

## Test/Build Signals
- Build signal is the Linux `sysinfo` dependency.
- Runtime checks should compare results with `/proc/meminfo` or system tools while accounting for unit conversion.
- There are no local tests, branches, or fallback paths beyond returning `0`.
