# Research: sources/cmake/Utilities/cmlibarchive/libarchive/filter_fork.h

## Purpose
This internal header declares the cross-platform child-process helper API used by libarchive filters that need to execute external commands.

## Important APIs/Data Structures
- `__archive_create_child(...)`: spawns a child command and returns writable stdin and readable stdout file descriptors to the parent. The final parameter is platform-specific:
  - `pid_t *out_child` on POSIX
  - `HANDLE *out_child` on Windows
- `__archive_check_child(int in, int out)`: waits until at least one side of the child pipe pair is ready for I/O or until a fallback delay expires.

## Control Flow
The header contains no runtime logic. It provides one declaration set selected by `_WIN32`/`__CYGWIN__`, allowing the source files `filter_fork_posix.c` and `filter_fork_windows.c` to share a common call surface.

## Dependencies
- Internal-only guard `__LIBARCHIVE_BUILD`.
- Platform types `pid_t` or `HANDLE` supplied by including translation units before this header is consumed.

## Integration Points
- Used by external-command filter implementations in libarchive's write/read pipelines.
- Encapsulates the platform split so callers do not need separate POSIX and Windows code.

## Risks
- The function signature exposes raw OS handles/file descriptors, so callers must close and manage them correctly.
- Platform-specific out-child types mean any caller using generic storage must preserve the conditional compilation pattern.

## Test/Build Signals
- Build success on both POSIX and Windows is the primary signal that the declaration matches the implementation files.
- Integration tests should confirm that callers can spawn a helper process, write to its stdin, read its stdout, and poll readiness through `__archive_check_child`.
