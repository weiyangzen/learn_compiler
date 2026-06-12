# Research: sources/cmake/Utilities/cmlibuv/src/unix/darwin.c

## Purpose
This file implements the main Darwin/macOS platform hooks for libuv: event-loop initialization via kqueue, high-resolution time, executable-path lookup, memory/load/resource queries, uptime, and CPU information reporting.

## Important APIs/Data Structures
- Platform hooks: `uv__platform_loop_init()`, `uv__platform_loop_delete()`, and `uv__hrtime()`.
- System-info APIs: `uv_exepath()`, `uv_get_free_memory()`, `uv_get_total_memory()`, `uv_get_constrained_memory()`, `uv_get_available_memory()`, `uv_loadavg()`, `uv_resident_set_memory()`, `uv_uptime()`, and `uv_cpu_info()`.
- Static state: `once` and `timebase` for one-time Mach timebase initialization.
- On older deployment targets, `mach_continuous_time` is resolved dynamically through `dlsym()`.

## Control Flow
- Loop initialization sets `loop->cf_state = NULL` and delegates backend setup to `uv__kqueue_init()`.
- `uv__hrtime()` lazily initializes Mach timebase data and then converts `mach_continuous_time()` values to nanoseconds.
- `uv_exepath()` calls `_NSGetExecutablePath()`, resolves the result with `realpath()`, and truncates safely into the caller buffer.
- Memory and CPU APIs query Mach or sysctl state, allocate output arrays where needed, and translate native counters into libuv’s expected units.
- `uv_cpu_info()` resolves model and frequency first, then calls `host_processor_info()` and fills one `uv_cpu_info_t` per CPU before freeing the Mach-allocated statistics buffer.

## Dependencies
- Internal headers: `uv.h`, `internal.h`.
- Darwin system APIs: Mach time, task info, host statistics, dyld executable path, sysctl, and kqueue/FSEvents support through broader backend code.
- For older macOS deployment targets, `dlfcn.h` is used to resolve `mach_continuous_time`.

## Integration Points
- `core.c` uses `uv__hrtime()` and platform loop hooks from this file on Darwin.
- FSEvents cleanup is delegated in `uv__platform_loop_delete()` via `uv__fsevents_loop_delete(loop)`.
- Application-facing APIs for exepath, memory, uptime, and CPU info route here on macOS.

## Risks
- There is notable OS-version sensitivity, especially around `mach_continuous_time` availability and CPU-frequency reporting on Apple Silicon.
- Several queries return `0` on failure instead of rich errors, which keeps APIs simple but can obscure root causes.
- The CPU info path duplicates the model string for each CPU, so allocation failure handling matters.

## Test/Build Signals
- The file is tightly coupled to Mach and Darwin APIs and will only build on Apple platforms.
- The deployment-target guard for macOS < 10.12 is a concrete compatibility signal.
