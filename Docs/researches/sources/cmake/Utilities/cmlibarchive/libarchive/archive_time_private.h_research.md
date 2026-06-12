# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_time_private.h

## Purpose
This internal header declares libarchive’s shared time-conversion helpers so Windows glue code and archive format code can convert among Unix, DOS, NTFS, and `FILETIME` timestamp formats without exposing those helpers publicly.

## Important APIs/Data Structures
- Declares `ntfs_to_unix(uint64_t ntfs, int64_t* secs, uint32_t* nsecs)`.
- Declares `dos_to_unix(uint32_t dos)`.
- Declares `unix_to_ntfs(int64_t secs, uint32_t nsecs)`.
- Declares `unix_to_dos(int64_t secs)`.
- On native Windows, declares `FILETIME_to_ntfs(const FILETIME* filetime)`.
- The only data-level structure exposed is the Windows SDK `FILETIME` type via conditional includes.

## Control Flow
There is no runtime logic here. Control flow is limited to preprocessor gating: the header enforces internal-only inclusion with `__LIBARCHIVE_BUILD`, always exposes the portable conversion prototypes, and conditionally includes Windows headers plus the `FILETIME` helper prototype when compiling for `_WIN32` outside Cygwin.

## Dependencies
- Requires `<stdint.h>` for fixed-width integer types.
- Pulls in `<windef.h>` and `<winbase.h>` for `FILETIME` on native Windows builds.
- Depends on libarchive build configuration defining `__LIBARCHIVE_BUILD`.

## Integration Points
- Implemented by `archive_time.c`.
- Consumed directly by `archive_windows.c` for Win32 stat emulation and time conversion.
- Serves as the private contract for any other internal code that needs DOS/NTFS timestamp translation.

## Risks
- Because it is private-only, accidental external inclusion becomes a build error rather than a supported usage pattern.
- The header is minimal, so any divergence between prototypes here and implementations in `archive_time.c` would break internal callers quickly.
- Windows-specific declarations depend on correct platform macro configuration; incorrect cross-compilation settings could expose or hide `FILETIME_to_ntfs` unexpectedly.

## Test/Build Signals
- The `#error` guard is an immediate build-time signal for misuse.
- Cross-platform builds should verify both native Windows and non-Windows preprocessing paths.
- Changes here should be validated indirectly by consumers such as `archive_windows.c` and archive format tests that exercise timestamp handling.
