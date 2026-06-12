# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry_copy_stat.c

## Purpose
This file provides the POSIX bulk-copy helper that imports a native `struct stat` into an `archive_entry`.

## Important APIs/Data Structures
It exports one function, `archive_entry_copy_stat(struct archive_entry *, const struct stat *)`. The logic is mostly a portability shim around the many platform-specific timestamp layouts embedded in `struct stat`.

## Control Flow
The function first copies access, change, and modification times, selecting nanosecond or microsecond subfields through a preprocessor cascade (`st_mtimespec.tv_nsec`, `st_mtim.tv_nsec`, `st_mtime_nsec`, `st_mtime_n`, `st_umtime`, `st_mtime_usec`, or none). Birthtime is copied when supported, otherwise explicitly unset. It then copies device id, gid, uid, inode, link count, rdev, size, and mode through the corresponding `archive_entry_set_*` APIs.

## Dependencies
This code depends only on `archive.h`, `archive_entry.h`, and system `stat` declarations. Its real portability dependency is the configuration layer that defines the `HAVE_STRUCT_STAT_*` macros.

## Integration Points
This helper is the main ingest path for POSIX file metadata collected from the filesystem. It normalizes native `stat` details into the wider-range `archive_entry` representation used throughout libarchive.

## Risks
The function is preprocessor-heavy; the active timestamp branch changes per platform and can silently degrade precision if configuration is wrong. Birthtime support is optional, so consumers must tolerate unset birthtimes. The helper trusts the incoming `struct stat` and performs no semantic validation beyond the downstream setter behavior.

## Test/Build Signals
Good signals are compilation across systems with different `struct stat` layouts and runtime tests that verify timestamp precision retention, explicit birthtime unsetting on unsupported platforms, and faithful transfer of mode/device/inode fields.
