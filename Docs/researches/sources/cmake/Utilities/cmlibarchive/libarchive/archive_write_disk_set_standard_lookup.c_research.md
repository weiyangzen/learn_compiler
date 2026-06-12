# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_disk_set_standard_lookup.c

## Purpose
This file installs the default user/group name lookup strategy for archive-to-disk extraction. It wraps `getpwnam`/`getgrnam` style resolution behind libarchive callback hooks and adds a small fixed-size cache to reduce repeated NSS lookups.

## Important APIs/Data Structures
- `archive_write_disk_set_standard_lookup(struct archive *)`: allocates caches and wires them into the archive object.
- `struct bucket`: cache entry with `name`, precomputed `hash`, and resolved numeric `id`.
- Lookup callbacks: `lookup_gid(...)` and `lookup_uid(...)`.
- Cleanup hook: `cleanup(void *)`.
- `hash(const char *)`: 32-bit PJW/ELF-style hash used for bucket selection.
- External hook targets: `archive_write_disk_set_group_lookup(...)` and `archive_write_disk_set_user_lookup(...)`.

## Control Flow
`archive_write_disk_set_standard_lookup()` allocates separate 127-slot caches for users and groups, then registers lookup and cleanup callbacks with the archive object. Later, when archive-write-disk code needs a UID or GID, the installed callback checks whether the incoming name is empty; if so, it returns the numeric ID already present in the archive entry. Otherwise it hashes the name, probes the single cache bucket for a match, and returns the cached ID on hit. On miss, it replaces the bucket contents, performs a system lookup using `getgrnam_r`/`getgrnam` or `getpwnam_r`/`getpwnam`, updates the numeric ID if resolution succeeds, stores that ID in the bucket, and returns it. `cleanup()` frees cached names and the cache array when the archive object replaces or discards the lookup strategy.

## Dependencies
- System account/group lookup facilities: `<pwd.h>`, `<grp.h>`, and their reentrant variants when available.
- Platform branches for Windows that currently do not implement name-to-ID translation.
- Libarchive integration points from `archive_write_disk_*lookup`.
- Standard memory and string APIs for cache maintenance.

## Integration Points
- Supplies the default `archive_write_disk_uid()` / `archive_write_disk_gid()` resolution path used by `archive_write_disk_posix.c` when restoring ownership metadata.
- Is intentionally split from the main disk writer because NSS-backed lookup can drag in substantial library code.
- Cleanup callbacks integrate with archive object lifecycle so caches are released when lookup functions are replaced or the object is freed.

## Risks
- The cache is a fixed-size one-bucket hash table with overwrite-on-collision semantics, so pathological name distributions can thrash and defeat caching.
- Lookup success depends on platform account databases and NSS configuration, which can vary widely and may block.
- Windows branches explicitly omit actual lookup logic, so names there degrade to the numeric IDs from the archive entry.
- If `strdup` for the cached name fails, the lookup still proceeds, but caching for that entry is lost.

## Test/Build Signals
- Build signal: the file conditionally compiles reentrant lookup logic when `HAVE_GETGRNAM_R` or `HAVE_GETPWNAM_R` is available.
- Runtime signal: cache allocation failure in `archive_write_disk_set_standard_lookup()` returns `ARCHIVE_FATAL`.
- Behavioral signal: repeated ownership lookups for the same usernames/group names should become cheaper after the first miss, while unknown names should cleanly fall back to the numeric IDs provided by the archive.
