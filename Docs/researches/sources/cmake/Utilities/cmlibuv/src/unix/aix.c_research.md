# Research: sources/cmake/Utilities/cmlibuv/src/unix/aix.c

## Purpose
This is the main AIX Unix backend for libuv. It implements the event provider using `pollset_*`, filesystem event watching through AHAFS when available, process-title handling, resource and CPU queries, interface enumeration, and several other AIX-only platform hooks.

## Important APIs/Data Structures
- Event-loop platform hooks: `uv__platform_loop_init()`, `uv__platform_loop_delete()`, `uv__io_fork()`, `uv__io_check_fd()`, `uv__io_poll()`, and `uv__platform_invalidate_fd()`.
- Filesystem watch support: `uv_fs_event_init()`, `uv_fs_event_start()`, `uv_fs_event_stop()`, `uv__fs_event_close()`, and internal AHAFS helpers such as `uv__setup_ahafs()`, `uv__parse_data()`, and `uv__ahafs_event()`.
- Process-title support: `uv_setup_args()`, `uv_set_process_title()`, `uv_get_process_title()`, and `uv__process_title_cleanup()`.
- System-information APIs: `uv_get_free_memory()`, `uv_get_total_memory()`, `uv_loadavg()`, `uv_resident_set_memory()`, `uv_uptime()`, `uv_cpu_info()`, and `uv_interface_addresses()`.
- Shared global state includes `original_exepath`, process-title mutex/argv storage, and AHAFS path helpers.

## Control Flow
- Loop initialization creates an AIX pollset backend and stores its descriptor in `loop->backend_fd`; deletion tears down both pollset and AHAFS filesystem descriptors.
- `uv__io_poll()` flushes queued watcher updates into the pollset, polls for events, special-cases signal watchers to run last, updates metrics, and recalculates timeouts when interrupted.
- AHAFS-based file watching resolves relative paths to absolute paths, verifies `/aha` is mounted, creates monitor files and directories, arms a `uv__io_t` watcher, and reads/parses monitor output in `uv__ahafs_event()` to synthesize `UV_CHANGE` or `UV_RENAME`.
- Process-title setup clones `argv`, caches the executable path for `uv_exepath()`, and later swaps `argv[0]` to update the visible process title.
- Interface enumeration builds a two-pass snapshot: first count active IPv4/IPv6 addresses, then allocate/copy names, addresses, netmasks, loopback flags, and physical addresses.

## Dependencies
- Internal headers: `uv.h`, `internal.h`.
- AIX libraries/APIs: `pollset_*`, `libperfstat`, `/proc`, `utmp`, `mntctl`, `vmount`, network `ioctl`s, and optionally `sys/ahafs_evProds.h`.
- Shared helpers from `strscpy.c`, `core.c`, and the generic event-loop code.

## Integration Points
- `core.c` relies on this file for the AIX backend implementation of polling, fd invalidation, process-title storage, and interface enumeration.
- `aix-common.c` shares the `original_exepath` and process-title mutex globals exported here.
- Filesystem events integrate with generic `uv_fs_event_t` handles but are implemented on AIX using AHAFS rather than inotify/kqueue/FSEvents.

## Risks
- AHAFS support is feature-rich but complex: mount detection, monitor-file creation, and text parsing all introduce platform-specific failure modes.
- `uv__io_poll()` contains substantial pollset bookkeeping with recovery paths for surprising backend state; changes here can destabilize the whole event loop.
- Process-title support rewrites `argv` pointers directly, so incorrect lifetime management would affect process introspection globally.
- Many helper functions ignore or downgrade certain errors for portability; behavior can vary significantly across AIX versions and installed features.

## Test/Build Signals
- The file is heavily gated by AIX-specific headers and optional `HAVE_SYS_AHAFS_EVPRODS_H`, so feature coverage depends on the build environment.
- A number of internal comments call out unchecked `uv__strscpy()` return values, which are concrete review points for robustness.
- Successful builds require `libperfstat` and AIX networking/process headers, making this one of the more platform-coupled Unix backends.
