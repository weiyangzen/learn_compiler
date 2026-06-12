# Research: sources/cmake/Utilities/cmlibuv/src/unix/aix-common.c

## Purpose
This file provides AIX-specific implementations of two shared Unix primitives: high-resolution time and executable-path resolution. It exists alongside the larger `aix.c` backend to hold portable helpers needed outside the main event-loop file.

## Important APIs/Data Structures
- `uint64_t uv__hrtime(uv_clocktype_t type)` converts AIX timebase data into nanoseconds.
- `int uv_exepath(char* buffer, size_t* size)` reconstructs the current executable path, optionally using a cached `original_exepath`.
- External globals from `aix.c`: `original_exepath`, `process_title_mutex`, `process_title_mutex_once`, and `init_process_title_mutex_once()`.

## Control Flow
- `uv__hrtime()` calls `read_wall_time()` and `time_base_to_time()`, then combines `tb_high` and `tb_low` into a nanosecond count.
- `uv_exepath()` validates arguments, checks the cached executable path under a mutex, and falls back to `getargs()` plus `uv__search_path()` when no cached value exists.
- The cached path branch truncates safely to the caller buffer and always NUL-terminates.

## Dependencies
- Internal headers: `uv.h`, `internal.h`.
- AIX system APIs: `read_wall_time()`, `time_base_to_time()`, `getargs()`, `procinfo.h`.
- Shared helpers from `core.c` such as `uv__search_path()`.

## Integration Points
- `core.c` exposes `uv_hrtime()` by delegating to this platform-specific `uv__hrtime()`.
- AIX process-title setup in `aix.c` populates `original_exepath`, which this file reuses.
- Any libuv API that reports the executable path on AIX goes through this implementation.

## Risks
- AIX lacks one direct executable-path syscall, so the fallback reconstruction via `argv[0]` and `PATH` search is inherently less authoritative than `/proc`-style systems.
- The file shares mutable process-title globals with `aix.c`; locking discipline is therefore important.

## Test/Build Signals
- The implementation is clearly AIX-only, depending on `procinfo.h` and timebase APIs unavailable elsewhere.
- Error mapping is conservative: bad inputs return `UV_EINVAL`, lookup failures defer to `uv__search_path()`.
