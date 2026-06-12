# Research: sources/cmake/Utilities/cmlibuv/src/unix/qnx.c

## Purpose
Provides QNX-specific implementations of libuv system-information APIs such as executable path, memory totals, RSS, uptime, and CPU model discovery.

## Important APIs/Data Structures
- `uv_exepath()` resolves `_cmdname(NULL)` through `realpath`.
- Memory helpers use either a helper `uv__read_pidin_info()` that shells out to `pidin info` or QNX process-control APIs such as `devctl(..., DCMD_PROC_ASINFO, ...)`.
- `uv_cpu_info()` reads `_syspage_ptr` CPU and strings tables to populate `uv_cpu_info_t`.

## Control Flow
- Load average is stubbed to zeros, signaling lack of a native implementation here.
- `uv__read_pidin_info()` runs `pidin info`, buffers output, searches for a marker substring, parses an MB count, and converts to bytes.
- RSS opens `/proc/self/ctl`, requests `procfs_asinfo`, and copies `rss`.
- CPU enumeration allocates one `uv_cpu_info_t` per `_syspage_ptr->num_cpu`, duplicates model strings from the syspage string table, and records clock speeds.

## Dependencies
- QNX headers: `sys/process.h`, `sys/neutrino.h`, `sys/memmsg.h`, `sys/procfs.h`, syspage APIs.
- Standard process helpers: `popen`, `fread`, `sscanf`, `realpath`, `clock_gettime`.
- libuv allocation and fd helpers.

## Integration Points
- Satisfies libuv's public system-info APIs on QNX.
- Mixes true kernel APIs with command-output parsing, which lets generic libuv callers keep a portable interface even when QNX lacks direct equivalents.

## Risks
- `uv_get_free_memory()` and `uv_get_total_memory()` depend on parsing `pidin info` output, which is comparatively fragile and locale/format sensitive.
- `uv_cpu_info()` fills model and speed but not CPU time counters, leaving those fields effectively uninitialized from this file.
- `uv_exepath()` ignores `realpath()` failure handling and may truncate through `strlcpy` without signaling the required buffer size.

## Test/Build Signals
- Build signal is the heavy reliance on QNX-only headers and `_syspage_ptr`.
- Stubs such as zeroed load average and command parsing show incomplete platform fidelity but deliberate portability coverage.
- Good runtime checks include `pidin` availability, syspage-based CPU enumeration, and `/proc/self/ctl` access permissions.
