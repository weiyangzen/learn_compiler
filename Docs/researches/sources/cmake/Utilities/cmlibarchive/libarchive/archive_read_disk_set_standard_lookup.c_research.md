# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_disk_set_standard_lookup.c

## Purpose
This file installs default uid/gid to uname/gname lookup callbacks for disk readers, using libc account/group database calls plus a small cache to avoid repeated expensive lookups.

## Important APIs / Data Structures
- `archive_read_disk_set_standard_lookup(struct archive *a)`: main entry point. On non-Windows it allocates user/group caches and registers lookup callbacks; on Windows it reports that the feature is unavailable.
- `struct name_cache`: stores the owning archive, a reusable scratch buffer, probe/hit counters, cache size, and a fixed-size hash table of `id -> name`.
- `lookup_uname()` / `lookup_gname()`: callback adapters used by `archive_read_disk`.
- `lookup_uname_helper()` / `lookup_gname_helper()`: platform-specific wrappers around `getpwuid[_r]` and `getgrgid[_r]`.
- `cleanup()`: frees cached names, scratch buffer, and cache objects.

## Control Flow
- On Windows, `archive_read_disk_set_standard_lookup()` immediately sets an error and returns `ARCHIVE_FATAL`.
- On POSIX-like systems it allocates separate caches for users and groups, initializes them to zero, and registers them with `archive_read_disk_set_gname_lookup()` and `archive_read_disk_set_uname_lookup()`.
- Each lookup callback hashes the numeric id to a slot with `id % cache->size`.
- If the slot already contains the same id, the cached name is returned. Missing lookups are memoized with the sentinel `NO_NAME`.
- Cache collisions evict the previous slot entry; positive cached strings are freed before reuse.
- Reentrant helper variants (`getpwuid_r`, `getgrgid_r`) grow the scratch buffer on `ERANGE` by doubling until the lookup succeeds or another error occurs. Non-reentrant fallback helpers call `getpwuid`/`getgrgid` directly and `strdup` the result.

## Dependencies
- Depends on POSIX account/group APIs from `<pwd.h>` and `<grp.h>`.
- Uses `archive.h` and the `archive_read_disk_set_*_lookup()` APIs exported by the disk-reader backend.
- Uses standard allocation and string helpers.

## Integration Points
- Intended to be called after `archive_read_disk_new()` when callers want textual owner/group names rather than numeric ids only.
- The callbacks it installs are consumed by `archive_read_disk_entry_from_file.c` and the POSIX/Windows disk-reader header paths via `archive_read_disk_uname()` and `archive_read_disk_gname()`.
- Cleanup is delegated back through the disk-reader object, which calls the registered cleanup functions during `_archive_read_free()`.

## Risks
- The cache is fixed-size and collision-based, so workloads with many distinct ids can thrash and lose most of the benefit.
- Negative lookups are cached, which is correct for a stable system database but can hide later account creation during a long-running process.
- Error reporting on `_r` helpers uses `errno`, but some libc implementations communicate failures primarily through the return code.
- Windows callers get a hard failure rather than a no-op fallback, so cross-platform code must account for that.

## Test / Build Signals
- Build behavior changes based on whether `_WIN32`/`__CYGWIN__` and `HAVE_GETPWUID_R`/`HAVE_GETGRGID_R` are defined.
- Good tests should cover successful lookups, negative caching, collision replacement, and cleanup behavior.
- Since this unit primarily installs callbacks, integration tests against `archive_read_disk_entry_from_file()` are more valuable than isolated compile-only coverage.
