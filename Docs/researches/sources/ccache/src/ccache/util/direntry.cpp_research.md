# Research: sources/ccache/src/ccache/util/direntry.cpp

## Purpose
Implements lazy filesystem metadata lookup through `util::DirEntry`, including extensive Windows-specific stat emulation.

## Important APIs/data structures
The file contains Windows helpers such as `get_proc_address`, `get_last_ntstatus`, `win32_file_attributes_to_stat_mode`, `win32_filetime_to_timespec`, `win32_file_information_to_stat`, and `win32_stat_impl`, plus the shared `DirEntry::size_on_disk()` and `DirEntry::do_stat()` implementation.

## Control flow
Platform-specific code first defines `lstat_func` and `stat_func`. `DirEntry::do_stat()` lazily populates cached metadata on first use: it attempts `fstat` for FD-backed entries on POSIX or `lstat`/Windows emulation otherwise, records whether the entry exists without and with symlink traversal, logs errors optionally, zero-fills the cached stat struct on missing entries, and memoizes the result for later accessors.

## Dependencies
Depends on path conversion helpers, logging, time conversions, file utilities, and substantial Win32 API surface for faithful metadata mapping.

## Integration points
`DirEntry` is used broadly across local storage cleanup, size accounting, temp-dir cleanup, and remote file backend behavior. Its lazy semantics are a hidden dependency for many callers that expect cheap construction and deferred syscalls.

## Risks
Cross-platform stat emulation is subtle, especially for symlinks, reparse points, delete-pending files, and executable-bit synthesis on Windows. Because missing entries are represented by zero-filled metadata plus cached error state, callers must use the right existence/query API.

## Test/build signals
The large Windows compatibility layer indicates this type is meant to unify filesystem behavior across platforms. Broad downstream use makes integration testing on both POSIX and Windows important.
