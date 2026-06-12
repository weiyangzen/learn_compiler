# Research: sources/cmake/Utilities/cmlibuv/src/unix/freebsd.c

## Purpose
This file implements the FreeBSD/DragonFlyBSD platform hooks for libuv. It covers kqueue loop setup, executable path lookup, memory/load/resource queries, CPU reporting, uptime, and `copy_file_range()` exposure where supported.

## Important APIs/Data Structures
- Platform hooks: `uv__platform_loop_init()` and `uv__platform_loop_delete()`.
- System-info APIs: `uv_exepath()`, `uv_get_free_memory()`, `uv_get_total_memory()`, `uv_get_constrained_memory()`, `uv_get_available_memory()`, `uv_loadavg()`, `uv_resident_set_memory()`, `uv_uptime()`, and `uv_cpu_info()`.
- File-copy helper: `uv__fs_copy_file_range()`.
- The implementation uses sysctl MIBs and `struct kinfo_proc` / CPU time arrays as its main native data structures.

## Control Flow
- Loop initialization simply delegates to `uv__kqueue_init()`.
- `uv_exepath()` reads `KERN_PROC_PATHNAME` via `sysctl()`, trims the trailing NUL from the kernel-reported size, and copies into the caller buffer with libuv truncation semantics.
- CPU info resolution first determines model, speed, CPU count, and the maximum cpuset size, then allocates arrays, reads `kern.cp_times`, and maps those counters into one `uv_cpu_info_t` per CPU.
- `uv__fs_copy_file_range()` forwards to the native syscall only on FreeBSD 13+ and not on DragonFly; otherwise it returns `ENOSYS`.

## Dependencies
- Internal headers: `uv.h`, `internal.h`.
- BSD system headers: `sys/sysctl.h`, `sys/resource.h`, `sys/user.h` or DragonFly variants, `vm/vm_param.h`, `paths.h`, `unistd.h`, `fcntl.h`.
- Shared kqueue backend support from the generic Unix layer.

## Integration Points
- `core.c` uses this file for the FreeBSD/DragonFly backend hooks and memory/CPU information APIs.
- Filesystem copy code can probe `uv__fs_copy_file_range()` to use the native optimized path when available.

## Risks
- Sysctl key differences between FreeBSD, DragonFly, and ARM variants are handled with multiple branches; drift in any one platform can silently break data collection.
- `uv_cpu_info()` allocates multiple buffers and reads kernel arrays sized by `maxcpus`, so mismatched sizing logic could corrupt memory or misreport CPUs.
- Available memory is defined as free memory only, which is simpler than Darwin’s richer accounting and may not match all caller expectations.

## Test/Build Signals
- The file contains explicit `__DragonFly__` and `__FreeBSD__` version-specific branches, so cross-BSD build coverage matters.
- `copy_file_range` support is compile- and version-gated, making `ENOSYS` a valid expected result on older systems.
