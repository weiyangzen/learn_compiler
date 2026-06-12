# Research: sources/gcc/gcc/config/i386/host-mingw32.cc

## Purpose
This file implements MinGW-specific host hooks for GCC precompiled headers. It selects allocation granularity, finds a likely reusable base address, and maps PCH files at a preferred address using Win32 virtual memory and file-mapping APIs.

## Important APIs/data structures
- `mingw32_gt_pch_alloc_granularity()`
- `mingw32_gt_pch_get_address(size_t, int)`
- `mingw32_gt_pch_use_address(void *&, size_t, int, size_t)`
- `w32_error(...)`
- `HOST_HOOKS_GT_PCH_GET_ADDRESS`, `HOST_HOOKS_GT_PCH_USE_ADDRESS`, `HOST_HOOKS_GT_PCH_ALLOC_GRANULARITY`
- `host_hooks`

## Control flow
1. `mingw32_gt_pch_alloc_granularity` queries `GetSystemInfo` and caches `dwAllocationGranularity`.
2. `mingw32_gt_pch_get_address` reserves a top-down virtual address region with `VirtualAlloc`, then immediately releases it to obtain a likely reusable address.
3. `mingw32_gt_pch_use_address` validates size and alignment, optionally creates a process-unique `Local\\MinGWGCCPCH-<pid>` file-mapping name on post-NT4 systems, creates a writable copy-on-write file mapping, and tries `MapViewOfFileEx` at the requested address.
4. If mapping at the preferred address fails, it retries with a system-chosen address so the PCH can later be relocated.
5. Errors are reported through `w32_error`, which formats `GetLastError()` text.

## Dependencies
- Host hook framework plus Win32 APIs from `windows.h`.
- Uses `_get_osfhandle`, `CreateFileMappingA`, `MapViewOfFileEx`, `VirtualAlloc`, `VirtualFree`, and version-detection APIs.

## Integration points
- Critical to PCH performance and correctness on MinGW hosts.
- Interacts with GCC's broader PCH relocation logic and with Windows session/global object namespace rules.

## Risks
- Windows mapping/address semantics are complex; concurrency and namespace collisions are explicitly handled here and are easy to regress.
- Alignment of offsets to allocation granularity is mandatory.
- A mapping at the wrong address can force relocation or cause PCH reuse failures.

## Test/build signals
- Host build success plus PCH creation/reuse tests on MinGW are the main signals.
- Concurrent PCH users and differing Windows versions are particularly important regression scenarios.
