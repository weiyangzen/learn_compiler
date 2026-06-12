# Research: sources/cmake/Utilities/cmlibuv/src/unix/bsd-proctitle.c

## Purpose
This file implements BSD process-title support using `setproctitle()`. It stores a libuv-owned copy of the current title and synchronizes reads and writes with a mutex.

## Important APIs/Data Structures
- Lifecycle/process-title APIs: `uv_setup_args()`, `uv_set_process_title()`, `uv_get_process_title()`, and `uv__process_title_cleanup()`.
- Static state: `process_title_mutex`, `process_title_mutex_once`, `process_title`, and `uv_saved_argv0`.
- `init_process_title_mutex_once()` lazily initializes the mutex.

## Control Flow
- `uv_setup_args()` duplicates `argv[0]` into both `process_title` and `uv_saved_argv0`, then returns the original `argv`.
- `uv_set_process_title()` duplicates the new title first, locks the mutex, swaps the stored title, calls `setproctitle("%s", title)`, and unlocks.
- `uv_get_process_title()` validates buffer arguments, locks the mutex, checks the stored title length, copies it if there is room, and returns `UV_ENOBUFS` if not.
- Cleanup only destroys the mutex; title strings themselves are not reclaimed here.

## Dependencies
- Internal headers: `uv.h`, `internal.h`.
- BSD runtime: `setproctitle()`.
- C/system headers: `sys/types.h`, `unistd.h`.

## Integration Points
- Generic process-title APIs on BSD route here instead of the Linux/AIX/macOS-specific implementations.
- Other libuv code may read `uv_saved_argv0` to preserve the original executable name.

## Risks
- The code retains duplicated title strings and does not free `uv_saved_argv0`; that is acceptable for process-lifetime state but worth noting.
- The stored title and the kernel-visible title can drift only if `setproctitle()` fails unexpectedly after allocation, though the code currently treats the call as void.

## Test/Build Signals
- The implementation is simple and assumes BSD libc support for `setproctitle()`.
- Lazy mutex initialization signals that process-title APIs may be called from multiple threads after startup.
