# Research: sources/cmake/Utilities/cmlibuv/src/unix/cygwin.c

## Purpose
This file supplies a small set of Cygwin-specific system-information APIs that are missing or unsuitable in the generic Unix layer: uptime, resident memory, CPU info, and memory-availability queries.

## Important APIs/Data Structures
- Implemented APIs: `uv_uptime()`, `uv_resident_set_memory()`, `uv_cpu_info()`, `uv_get_constrained_memory()`, and `uv_get_available_memory()`.
- It relies on `struct sysinfo` and `/proc/self/stat` parsing rather than deeper platform-specific abstractions.

## Control Flow
- `uv_uptime()` is a direct `sysinfo()` call.
- `uv_resident_set_memory()` slurps `/proc/self/stat`, finds the RSS field after the process name, parses it as a long, then multiplies by `sysinfo.mem_unit`.
- `uv_cpu_info()` is intentionally unimplemented and returns `UV_ENOSYS`.
- Constrained memory is reported as unknown (`0`), while available memory defers to `uv_get_free_memory()`.

## Dependencies
- Internal headers: `uv.h`, `internal.h`.
- System headers: `sys/sysinfo.h`, `unistd.h`.
- Shared helper `uv__slurp()` from `core.c`.

## Integration Points
- Generic libuv APIs for memory and uptime route here on Cygwin instead of through Linux or BSD implementations.
- The resident-memory implementation depends on the shared file-reading utility from the Unix core layer.

## Risks
- `/proc/self/stat` parsing is field-position dependent and can be brittle if the procfs format changes.
- `uv_cpu_info()` being unimplemented means higher-level consumers need to handle `UV_ENOSYS` gracefully on Cygwin.

## Test/Build Signals
- The file is intentionally minimal and platform-specific.
- Its main observable build/runtime signals are one supported path (`uptime`, `rss`) and one explicit unsupported path (`cpu_info`).
