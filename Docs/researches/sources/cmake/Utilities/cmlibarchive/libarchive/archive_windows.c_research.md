# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_windows.c

## Purpose
This file is libarchive’s Windows compatibility layer. It emulates enough POSIX-like file, stat, path, process, and errno behavior for the rest of libarchive to run mostly unchanged on native Win32.

## Important APIs/Data Structures
- Path helpers: `__la_win_permissive_name`, `__la_win_permissive_name_w`, `la_CreateFile`.
- I/O wrappers: `__la_open`, `__la_wopen`, `__la_read`, `__la_write`, and optionally `__la_lseek`.
- Stat wrappers: internal `struct ustat`, `__hstat`, `copy_stat`, `__la_fstat`, `__la_stat`, `copy_seek_stat`, `__la_seek_fstat`, `__la_seek_stat`.
- Process/error helpers: `__la_waitpid`, `__la_dosmaperr`.
- Archive-entry normalization: `replace_pathseparator`, `fix_pathseparator`, `__la_win_entry_in_posix_pathseparator`.
- Uses hashed inode emulation via `getino(struct ustat *ub)`.

## Control Flow
The file is organized around Windows-specific shims. Path conversion expands ordinary paths to extended-length `\\?\` or `\\?\UNC\` form when needed. Open wrappers first try regular CRT/ANSI APIs, then fall back to permissive wide paths for long names and directory handling. Stat emulation opens a handle, gathers `BY_HANDLE_FILE_INFORMATION`, converts Win32 times through `FILETIME_to_ntfs` and `ntfs_to_unix`, synthesizes POSIX mode bits, size, inode/link metadata, and executable bits from filename extensions. Read/write/seek wrappers translate Win32 errors into `errno`. Entry normalization clones archive entries only when backslashes are present and rewrites separators to `/`. Finally, `__la_dosmaperr` linearly maps common Win32 error codes to POSIX-style errno values.

## Dependencies
- Compiles only on `_WIN32` and not Cygwin.
- Depends on `archive_time_private.h` for NTFS/FILETIME conversion helpers.
- Uses `archive_entry` cloning/accessors and `archive_wstring` utilities from libarchive internals.
- Relies heavily on Win32 APIs such as `CreateFileW`, `GetFileInformationByHandle`, `ReadFile`, `WriteFile`, `GetFullPathNameW`, and process APIs.

## Integration Points
- Paired with `archive_windows.h`, which remaps POSIX-looking calls/macros onto these implementations for the rest of libarchive.
- Temp-file creation in `archive_util.c` reuses `__la_win_permissive_name_w` and `la_dosmaperr`.
- Any reader/writer code using `open`, `stat`, `read`, `write`, or archive-entry path access on Windows indirectly passes through this file.

## Risks
- Inode/device emulation is intentionally approximate; comments acknowledge that Windows does not map cleanly onto POSIX `dev`/`ino`, which can affect APIs that rely on uniqueness.
- Path handling is complex and heavily branchy around long paths, UNC paths, UWP/Desktop API differences, and directories, making regressions platform-specific and easy to miss.
- `__la_seek_stat` copies converted metadata even if `__hstat` fails, so callers must respect the returned status and not trust output blindly on error.
- Executable-bit inference from file extensions is heuristic, not filesystem-backed.

## Test/Build Signals
- The header comments explicitly call out MinGW, Visual Studio, and Cygwin as distinct environments, so broad Windows toolchain coverage matters.
- Long-path, directory-open, stat, and path-separator tests are especially important because much of the complexity exists to preserve those behaviors.
- Time conversion correctness depends on the shared helpers in `archive_time.c`, so Windows stat tests are an indirect signal for that layer too.
