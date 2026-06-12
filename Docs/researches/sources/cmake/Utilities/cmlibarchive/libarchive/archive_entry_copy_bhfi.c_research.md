# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry_copy_bhfi.c

## Purpose
This Windows-specific helper bulk-copies metadata from a `BY_HANDLE_FILE_INFORMATION` record into an `archive_entry`.

## Important APIs/Data Structures
The only exported function is `archive_entry_copy_bhfi(struct archive_entry *, BY_HANDLE_FILE_INFORMATION *)`. It depends on Windows `FILETIME` values and the private time conversion helpers `FILETIME_to_ntfs()` and `ntfs_to_unix()`.

## Control Flow
The function converts access, modification, and creation timestamps from Windows NTFS time to Unix seconds/nanoseconds, then stores them with `archive_entry_set_atime`, `set_mtime`, and `set_birthtime`. It also mirrors creation time into ctime, sets the volume serial number as device id, reconstructs a 64-bit inode from `nFileIndexHigh/Low`, copies link count and file size, and deliberately does not set mode.

## Dependencies
The file is compiled only on `_WIN32` non-Cygwin builds. It includes `archive_time_private.h`, `archive_private.h`, and `archive_entry.h`.

## Integration Points
This is a bulk-ingest helper for Windows disk metadata acquisition. It complements the POSIX-side `archive_entry_copy_stat()` by populating the same portable `archive_entry` fields from a native Windows structure.

## Risks
Mode bits are intentionally left unset, so callers cannot assume a complete entry after this helper alone. Ctime is synthesized from creation time rather than a distinct NTFS change time field, which is a semantic approximation. Any bug in the NTFS-to-Unix conversion propagates directly into archive timestamps.

## Test/Build Signals
The build signal is simple: this file should compile only on supported Windows targets. Runtime checks should validate 64-bit inode/file-size assembly and correct timestamp conversion for representative `BY_HANDLE_FILE_INFORMATION` inputs.
