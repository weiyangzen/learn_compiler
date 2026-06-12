# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry_stat.c

## Purpose
This file materializes a native `struct stat` view from the portable `archive_entry` object.

## Important APIs/Data Structures
It exports `archive_entry_stat(struct archive_entry *)`, using the private cached `entry->stat` pointer and `entry->stat_valid` flag defined in `archive_entry_private.h`.

## Control Flow
On first call, the function allocates a zeroed `struct stat` and marks it invalid. If `stat_valid` is already set, it returns the cached structure directly. Otherwise it repopulates the native `struct stat` by reading through public `archive_entry_*` accessors rather than touching private fields directly. That choice forces any deferred conversions, such as device-number reconstruction or charset-independent scalar normalization, to happen consistently. It then copies high-resolution timestamps into whichever `struct stat` nanosecond or microsecond fields exist on the host. If the entry size cannot be represented in `off_t`, it is clamped to zero. Finally it marks the cache valid.

## Dependencies
The file depends on system `struct stat` layout macros, `archive_entry.h`, and `archive_entry_private.h`.

## Integration Points
This is the reverse companion to `archive_entry_copy_stat()`. Callers needing a native `struct stat` for compatibility with other APIs or code paths use this materialized view.

## Risks
The cached `stat` must be invalidated whenever relevant entry fields change; that contract is enforced elsewhere, so bugs can surface here as stale data. Size truncation to zero on `off_t` overflow is safe but lossy. Platform timestamp field selection is configuration-sensitive.

## Test/Build Signals
Good signals include cache reuse after repeated calls, invalidation after setters, exact propagation of subsecond timestamps, and explicit coverage for large sizes that overflow native `off_t`.
