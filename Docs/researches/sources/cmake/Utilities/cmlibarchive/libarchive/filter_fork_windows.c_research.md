# Research: sources/cmake/Utilities/cmlibarchive/libarchive/filter_fork_windows.c

## Purpose
This file implements the Windows version of libarchive's child-process helper. It resolves a command to an executable path, builds a command line, creates inheritable pipes, launches the child with redirected standard handles, and provides a coarse polling helper.

## Important APIs/Data Structures
- `__archive_create_child(const char *cmd, int *child_stdin, int *child_stdout, HANDLE *out_child)`: Windows spawn routine.
- `__archive_check_child(int in, int out)`: readiness shim implemented as `Sleep(100)`.
- `la_GetFunctionUser32` and `la_WaitForInputIdle`: delay-load `user32.dll` and `WaitForInputIdle` to preserve compatibility with Windows editions that lack `user32`.
- `struct archive_cmdline`: parsed command/argv representation.
- `struct archive_string`: libarchive dynamic string used to build the full executable path and command line.

## Control Flow
1. The implementation is enabled only for native Windows, excluding Cygwin.
2. `__archive_create_child` parses the command using `__archive_cmdline_parse`.
3. It resolves the executable with `SearchPathA`, appending `.exe` when the command path lacks a plausible extension.
4. It rebuilds a Windows command line string from parsed arguments, quoting argv[0] when it contains spaces and appending additional arguments separated by spaces.
5. It creates inheritable stdout and stdin pipes, marks the parent-retained ends noninheritable, duplicates stderr from the current process, and prepares `STARTUPINFOA` with redirected std handles.
6. `CreateProcessA` launches the child hidden. `la_WaitForInputIdle` is called best-effort, then the original process and thread handles are closed.
7. The retained pipe handles are converted to CRT file descriptors with `_open_osfhandle`, and `OpenProcess(PROCESS_QUERY_INFORMATION, ...)` creates the exported child handle.
8. Any failure enters the `fail` cleanup block, which closes outstanding handles, frees strings/command state, and returns `ARCHIVE_FAILED`.
9. On non-desktop Windows partitions, `__archive_create_child` is stubbed to always fail.
10. `__archive_check_child` ignores its arguments and just sleeps briefly.

## Dependencies
- Windows APIs: `SearchPathA`, `CreatePipe`, `SetHandleInformation`, `DuplicateHandle`, `CreateProcessA`, `OpenProcess`, `_open_osfhandle`, and handle-management functions.
- Libarchive helpers: `archive_cmdline_private.h` and `archive_string.h`.
- Optional `user32.dll` for `WaitForInputIdle`.

## Integration Points
- Provides the same abstract spawn API as `filter_fork_posix.c`, allowing filter code to stay platform-neutral.
- Bridges Win32 handles to CRT file descriptors because much of libarchive's I/O code operates on Unix-like integer descriptors.
- The delayed `user32` loading is an integration concession to Windows SKUs without GUI subsystems.

## Risks
- Command-line rebuilding is much less exact than Windows' full quoting rules; arguments containing spaces or shell-sensitive characters beyond the simple handled cases may be misrepresented.
- `__archive_check_child` is only a timed delay, not a real readiness probe, so Windows callers get weaker backpressure semantics than POSIX callers.
- The function converts handles to CRT descriptors before opening the process handle for status queries; partial failures here can leak complexity into cleanup and caller behavior.
- Non-desktop Windows partitions are unsupported and fail unconditionally.

## Test/Build Signals
- A desktop Windows build is needed to exercise the real implementation; non-desktop builds should verify the stub behavior.
- Good tests should cover executable lookup with and without `.exe`, stdio round trips through the returned descriptors, and failure cleanup for nonexistent commands.
- The delay-loaded `WaitForInputIdle` path is a useful compatibility signal on headless or reduced Windows installations.
