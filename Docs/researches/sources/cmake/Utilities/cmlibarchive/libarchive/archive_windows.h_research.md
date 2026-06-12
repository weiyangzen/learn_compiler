# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_windows.h

## Purpose
This internal header defines the Win32-facing portability contract for libarchive. It remaps POSIX-style names, fills in missing constants/macros, and declares the compatibility functions implemented in `archive_windows.c` so the rest of libarchive can compile with mostly POSIX-oriented code on Windows.

## Important APIs/Data Structures
- Macro remaps such as `open -> __la_open`, `_wopen -> __la_wopen`, `read -> __la_read`, `write -> __la_write`, `fstat -> __la_fstat`, `lstat -> __la_stat`, and optionally `lseek -> __la_lseek`.
- Definitions for missing file mode bits, `S_IS*` predicates, permission masks, `F_*` constants, `FD_CLOEXEC`, `O_NONBLOCK`, and access constants `R_OK/W_OK/X_OK/F_OK`.
- Function declarations: `__la_seek_fstat`, `__la_seek_stat`, `__la_fstat`, `__la_lseek`, `__la_open`, `__la_wopen`, `__la_read`, `__la_stat`, `__la_waitpid`, `__la_write`, `__la_win_permissive_name`, `__la_win_permissive_name_w`, `__la_dosmaperr`, `__la_win_entry_in_posix_pathseparator`.
- Compatibility declarations for older SDK gaps such as `GetVolumePathNameW` and allocated-range structures.

## Control Flow
Runtime control flow is absent; the file is almost entirely preprocessor policy. It first enforces internal-only use, includes Windows/CRT headers, then progressively defines aliases and fallback constants depending on compiler and SDK flavor. Conditional branches handle Borland, Watcom, MinGW, older MSVC, UWP/Desktop API differences, and whether secure APIs or certain headers are present.

## Dependencies
- Requires `__LIBARCHIVE_BUILD` and Windows headers.
- Includes `archive_platform_stat.h` for libarchive’s stat abstractions.
- Its declarations must stay in sync with `archive_windows.c`.

## Integration Points
- Included by Windows-targeted libarchive builds so source files can call `open`, `fstat`, `waitpid`, and related names transparently.
- Supports both library code and libarchive test code according to the file comments.
- Bridges compile-time environment differences across multiple Windows compilers/SDKs.

## Risks
- Macro remapping at this scale can hide behavior changes and make debugging harder when a call site appears POSIX-like but lands in Win32 compatibility code.
- The file carries many compiler/SDK-specific branches; stale compatibility blocks can silently rot if older environments are no longer exercised.
- Several comments explicitly mark areas as TODO or uncertain (`O_NONBLOCK`, off_t usage), which indicates technical debt in the portability boundary.

## Test/Build Signals
- The comments demand testing across MinGW, Visual Studio, and Cygwin; that is the primary build signal for this header.
- Because many definitions are compile-time only, preprocessing/build success across Windows variants matters as much as runtime tests.
- Internal-only `#error` guarding helps catch misuse early during compilation.
