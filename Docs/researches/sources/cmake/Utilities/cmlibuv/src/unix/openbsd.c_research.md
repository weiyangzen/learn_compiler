# Research: sources/cmake/Utilities/cmlibuv/src/unix/openbsd.c

## Purpose
Provides the OpenBSD-specific implementations of libuv's generic Unix platform hooks for loop setup, executable path lookup, load average, memory totals, uptime, RSS, and CPU inventory.

## Important APIs/Data Structures
- `uv__platform_loop_init()` delegates backend creation to `uv__kqueue_init()`, so OpenBSD uses the shared kqueue event backend rather than implementing a custom poller here.
- `uv_loadavg()`, `uv_get_free_memory()`, `uv_get_total_memory()`, `uv_resident_set_memory()`, `uv_uptime()`, and `uv_cpu_info()` translate OpenBSD `sysctl()` and kernel structs (`loadavg`, `uvmexp`, `kinfo_proc`) into libuv's portable APIs.
- `uv_exepath()` depends on the global `uv_saved_argv0` and `uv__search_path()` rather than `/proc`-style process metadata.

## Control Flow
- Loop initialization is trivial: create kqueue state and leave deletion empty because the kqueue cleanup lives elsewhere in the shared backend.
- System information functions build `sysctl` MIB arrays, request kernel data, and either fill portable outputs or return `0`/`UV__ERR(errno)` on failure.
- `uv_cpu_info()` first resolves CPU model, online count, and clock speed, allocates a `uv_cpu_info_t` array, then iterates `KERN_CPTIME2` per CPU to populate time counters and duplicate the model string.

## Dependencies
- Internal libuv helpers: `uv__kqueue_init`, `uv__search_path`, `uv__malloc`, `uv__free`, `uv__strdup`.
- OpenBSD kernel interfaces: `sysctl`, `sysconf`, `getpagesize`, `time`, `getpid`, `CTL_VM`, `CTL_HW`, `CTL_KERN`.

## Integration Points
- Satisfies libuv's cross-platform public APIs such as `uv_cpu_info()`, `uv_uptime()`, and `uv_exepath()` for OpenBSD builds.
- Feeds shared libuv memory/CPU consumers with OpenBSD-native units converted to libuv's expected bytes and millisecond-ish CPU tick scaling.

## Risks
- `uv_exepath()` fails if `uv_saved_argv0` was never initialized, so caller setup order matters.
- `uv_cpu_info()` ignores unsupported `HW_CPUSPEED` only for `EOPNOTSUPP`; other sysctl failures unwind the whole call.
- `uv_get_constrained_memory()` always returns `0`, so consumers cannot distinguish "no limit" from "unsupported".

## Test/Build Signals
- Build-time signal is OpenBSD-only header usage (`sys/sched.h`, `sys/sysctl.h`) plus the expectation that the shared kqueue backend is available.
- Error paths consistently use `UV__ERR(errno)` and allocation rollback, which are strong signs this file sits on libuv's public API surface.
- No inline self-tests exist; correctness is primarily indicated by successful OpenBSD compilation and higher-level libuv system-info tests.
