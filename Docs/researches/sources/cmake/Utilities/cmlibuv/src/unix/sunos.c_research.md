# Research: sources/cmake/Utilities/cmlibuv/src/unix/sunos.c

## Purpose
Provides the Solaris/illumos platform port for libuv, including event-loop integration through event ports, procfs-based system info, filesystem watching, and interface enumeration.

## Important APIs/Data Structures
- Event backend hooks: `uv__platform_loop_init`, `uv__platform_loop_delete`, `uv__io_fork`, `uv__platform_invalidate_fd`, `uv__io_check_fd`, `uv__io_poll`.
- System info APIs: `uv__hrtime`, `uv_exepath`, memory getters, `uv_loadavg`, `uv_resident_set_memory`, `uv_uptime`, `uv_cpu_info`, `uv_interface_addresses`.
- Filesystem watch APIs: `uv_fs_event_init`, `uv_fs_event_start`, `uv_fs_event_stop`, `uv__fs_event_close`, plus helper `uv__fs_event_rearm`.
- Uses event-port structures `port_event`, filesystem port handles, `kstat`, and procfs structs like `psinfo_t`.

## Control Flow
- Loop init creates an event-port fd and marks it CLOEXEC; polling associates pending watcher fds into the backend before each wait.
- `uv__io_poll()` wraps `port_getn()`, works around known kernel bugs, dispatches ordinary fd events, requeues one-shot event-port watchers for rearming, and defers signal watcher delivery until the end of the cycle.
- Filesystem watching optionally uses `PORT_SOURCE_FILE`, with each fired event requiring explicit rearm; close handling defers final cleanup if a queued event may still reference the handle.
- CPU and uptime queries use `kstat` lookups, while RSS and executable path come from procfs.
- Interface enumeration uses `getifaddrs`, filters to active AF_INET/AF_INET6 interfaces, and fills MAC addresses with either `sockaddr_dl` data or an ARP ioctl fallback.

## Dependencies
- Solaris/illumos APIs: event ports (`port_create`, `port_associate`, `port_getn`), `kstat`, procfs, `gethrtime`.
- Standard libuv watcher and queue internals.
- Optional `PORT_SOURCE_FILE` support for file watching and `getifaddrs` for interface discovery.

## Integration Points
- Serves as the complete Solaris backend counterpart to `posix-poll.c`, `os390.c`, and kqueue-based ports.
- Used by shared signal, process, and stream layers via the generic watcher contracts implemented here.
- Filesystem event support plugs into the same `uv_fs_event_t` public API used on other platforms.

## Risks
- The backend includes explicit workarounds for Solaris kernel bugs, so regressions can come from changes in underlying kernel behavior.
- Event ports are one-shot; missed rearming would silently stall a watcher.
- Some capabilities are conditional (`PORT_SOURCE_FILE`, `SUNOS_NO_IFADDRS`), so runtime feature coverage depends on build environment and OS version.

## Test/Build Signals
- Event-port specific constants and bug-workaround comments are strong indicators that this file encodes production experience rather than a thin wrapper.
- Validation should cover watcher rearming, filesystem events, procfs path/RSS reads, `kstat`-based CPU info, and interface address enumeration with MAC extraction.
- The local `strnlen` fallback signals concern for older POSIX levels during bootstrap or legacy builds.
