# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_platform_stat.h

## Purpose
Defines a portable seek/stat abstraction used where libarchive needs a uniform file-size and metadata view across POSIX and Windows implementations.

## Important APIs/data structures
- `la_seek_t`: `int64_t` on Windows, `off_t` elsewhere.
- `struct la_seek_stat` / `la_seek_stat_t`: custom reduced stat structure on Windows, alias to `struct stat` elsewhere.
- `la_seek_fstat` and `la_seek_stat` macros dispatch to Windows wrappers `__la_seek_fstat/__la_seek_stat` or directly to `fstat/stat`.

## Control flow
Compile-time selection splits between Win32 and non-Windows environments. On Windows, callers use wrapper functions that must translate native file metadata into the reduced `la_seek_stat_t` structure. On POSIX, the macros pass straight through to libc.

## Dependencies
- Platform types such as `ino_t`, `gid_t`, `uid_t`, `dev_t`, `off_t`, and `struct stat`.
- Windows wrapper functions implemented elsewhere when targeting Win32.

## Integration points
Any code that needs seekable-file metadata without caring about the full platform `stat` layout can include this header. It isolates Windows-specific `_lseeki64`-style size handling from generic code.

## Risks
The Windows structure is intentionally narrower than full POSIX `struct stat`, so any caller assuming missing fields exist would break. The header also depends on external wrapper implementations not present here; mismatched semantics between those wrappers and POSIX `stat` would be subtle.

## Test/build signals
Compilation on both Windows and POSIX is essential. Runtime tests should verify wrapper-filled metadata fields, especially 64-bit sizes and device/inode fields, match caller expectations on Windows.

