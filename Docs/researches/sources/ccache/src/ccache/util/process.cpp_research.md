# Research: sources/ccache/src/ccache/util/process.cpp
## Purpose
`process.cpp` implements small but important process-global helpers: discovering the current executable path, caching the hostname, and tracking the current process umask.

## Important APIs/Data Structures
The file uses a static `g_umask` initialized by reading and immediately restoring the real process umask. It implements `get_executable_path`, `get_hostname`, `get_umask`, and `set_umask`.

## Control Flow
Executable-path lookup is platform-specific: `GetModuleFileNameW` on Windows, `_NSGetExecutablePath` on macOS, and `/proc/self/exe` via `readlink` on Linux-like systems. `get_hostname` memoizes into a static buffer. `set_umask` updates both `g_umask` and the actual process mask via `umask()`.

## Dependencies
It depends on `filesystem.hpp`, `wincompat.hpp`, and OS headers such as `windows.h`, `unistd.h`, or `mach-o/dyld.h`.

## Integration Points
Temporary-file creation and `UmaskScope` depend on the umask helpers. Lock acquisition metadata uses `get_hostname`, and any tool needing self-location can use `get_executable_path`.

## Risks
The cached `g_umask` can diverge if some external code calls `umask` directly instead of going through this helper. Hostname caching also assumes the value does not need refreshing during process lifetime.

## Test/Build Signals
Cross-platform executable-path resolution is the main build/runtime signal. The static umask cache makes behavior-sensitive tests around `set_umask` worthwhile.
