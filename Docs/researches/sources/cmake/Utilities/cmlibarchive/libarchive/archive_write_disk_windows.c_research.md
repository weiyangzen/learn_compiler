# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_disk_windows.c

## Purpose
This file implements the Windows-specific `archive_write_disk` backend that extracts archive entries onto the filesystem instead of serializing them into an archive stream. It owns path sanitization, object creation, file data writes, deferred metadata fixups, and Windows API adaptation for restore semantics.

## Important APIs/Data Structures
- `struct archive_write_disk`: per-extraction state, including the cloned `archive_entry`, target pathname buffers, file handle, pending `todo` flags, deferred fixup list, skip-file identity, and user/group lookup callbacks.
- `struct fixup_entry`: deferred post-pass work item for directories and other paths that need mode, time, ACL, or file-flag restoration after later children have been extracted.
- Public entry points: `archive_write_disk_new`, `archive_write_disk_set_options`, `archive_write_disk_set_skip_file`, `archive_write_disk_set_group_lookup`, `archive_write_disk_set_user_lookup`, `archive_write_disk_gid`, `archive_write_disk_uid`.
- Vtable hooks: `_archive_write_disk_header`, `_archive_write_disk_data`, `_archive_write_disk_data_block`, `_archive_write_disk_finish_entry`, `_archive_write_disk_close`, `_archive_write_disk_free`, `_archive_write_disk_filter_bytes`.

## Control Flow
- `archive_write_disk_new` allocates the writer, sets the vtable, records `start_time`, snapshots `umask`, and initializes the path-safety cache.
- `_archive_write_disk_header` finishes any prior entry, clones the incoming `archive_entry`, normalizes the path, computes `todo` and `deferred` work based on extract flags, optionally validates secure-symlink rules, then calls `restore_entry`.
- `restore_entry` handles overwrite policy, automatic parent-directory creation, safe-write temp files, conflict resolution against existing dirs/files/symlinks, and finally delegates one object-creation syscall path to `create_filesystem_object`.
- `_archive_write_disk_data` and `_archive_write_disk_data_block` funnel writes through `write_data_block`, which handles offset writes, sparse-hole skipping, truncation to declared size, and `WriteFile`/`OVERLAPPED` usage.
- `_archive_write_disk_finish_entry` truncates or pads to final size, resolves UID/GID lookups, applies ownership/mode/xattrs/fflags/timestamps/ACLs in a specific order, closes the handle, and renames safe-write temp files into place.
- `_archive_write_disk_close` depth-sorts deferred fixups and replays delayed times, modes, ACLs, and flags after all entries have been restored.

## Dependencies
- Win32 filesystem APIs: `CreateFileW/CreateFile2`, `CreateDirectoryW`, `WriteFile`, `SetFileTime`, `DeviceIoControl`, `GetFileAttributesW`, `SetFileAttributesW`, `_wrename`, `_wunlink`, `_wrmdir`.
- Libarchive internals: `archive_entry_*`, `archive_acl_*`, `archive_wstring_*`, `archive_set_error`, `__archive_clean`, `__la_win_permissive_name_w`, `unix_to_ntfs`, `ntfs_to_unix`.
- POSIX-style helpers where available: `umask`, `fchmod/lchmod`, `la_ftruncate`, `symlink`.

## Integration Points
- This is the extraction-side peer to libarchive’s writer state machine: higher-level extraction code drives it through the generic archive vtable.
- Path cleanup and secure-symlink checks are tightly coupled to extract flags such as `ARCHIVE_EXTRACT_SECURE_NODOTDOT`, `ARCHIVE_EXTRACT_SECURE_NOABSOLUTEPATHS`, `ARCHIVE_EXTRACT_SECURE_SYMLINKS`, `ARCHIVE_EXTRACT_UNLINK`, and `ARCHIVE_EXTRACT_SAFE_WRITES`.
- Deferred metadata restoration integrates with ACL, timestamp, and flag logic so directory permissions and times can be repaired after descendant extraction mutates them.

## Risks
- Windows-specific path rewriting is security-sensitive; mistakes in `cleanup_pathname` or `check_symlinks` would affect traversal and overwrite safety.
- ACL support is a stub and xattr restore is effectively unsupported except for a one-time warning, so archives with rich metadata restore incompletely on this platform.
- Safe writes are not atomic on Windows because final rename happens after explicit unlink of the destination.
- Sparse handling depends on archive sparse metadata and a fixed hole threshold, so pathological layouts or size mismatches could behave unexpectedly.

## Test/Build Signals
- This file is only relevant on Windows builds and is guarded accordingly.
- Compile-time branches depend on `_WIN32_WINNT`, `HAVE_SYMLINK`, `HAVE_LCHMOD`, and `HAVE_FCHMOD`.
- The presence of many Win32 error-mapping paths, safe-write branches, and deferred fixup code suggests tests should cover overwrite policies, symlink security, sparse files, temp-file renames, directory timestamp restoration, and unsupported metadata warnings.
