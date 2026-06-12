# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_disk_acl_freebsd.c

## Purpose
This file is the FreeBSD ACL bridge between on-disk ACL representations and libarchive's internal `archive_entry` ACL model. It handles both POSIX.1e ACLs and, when enabled, FreeBSD NFSv4 ACLs. Its read path populates an `archive_entry` from filesystem ACL metadata, and its write path serializes an abstract `archive_acl` back to the kernel ACL APIs.

## Important APIs/Data Structures
`acl_perm_map_t` maps libarchive permission bits to FreeBSD ACL constants. `translate_acl()` is the core decode routine: it walks kernel ACL entries, resolves user/group qualifiers, maps permission and inheritance bits, and calls `archive_entry_acl_add_entry()`. `set_acl()` performs the inverse conversion from `archive_acl` iteration to `acl_t` construction. The public entry points are `archive_read_disk_entry_setup_acls()` and `archive_write_disk_set_acls()`.

## Control Flow
The read side clears any prior entry ACLs, resolves an accessible path or file descriptor, then prefers NFSv4 ACL retrieval when that feature is compiled in. Trivial ACLs are filtered out with `acl_is_trivial_np()`. If no NFSv4 ACL is used, the function reads access ACLs and, for directories, default ACLs. Each retrieved ACL is translated entry-by-entry into libarchive's portable form. The write side checks `archive_acl_types()` and dispatches to `set_acl()` for access/default POSIX.1e ACLs or for NFSv4 ACLs. Errors that indicate unsupported filesystems are downgraded to success; translation or syscall failures become warnings.

## Dependencies
The implementation depends on FreeBSD `<sys/acl.h>` APIs such as `acl_get_fd_np`, `acl_get_link_np`, `acl_get_file`, `acl_set_fd_np`, and brand-specific helpers like `acl_get_brand_np`. It also relies on `archive_read_disk_private.h` and `archive_write_disk_private.h` for path setup and disk-layer integration, plus `archive_entry.h` for the portable ACL model.

## Integration Points
This code is wired into libarchive's read-disk and write-disk flows through the two exported functions. It integrates with `archive_entry` ACL storage, with name resolution helpers `archive_read_disk_uname()` and `archive_read_disk_gname()`, and with archive error reporting through `archive_set_error()`.

## Risks
Behavior changes with compile-time feature flags, especially `ARCHIVE_ACL_FREEBSD_NFS4`. Brand mismatches between ACL payloads and requested entry types are explicitly rejected. Symlink handling depends on availability of `acl_set_link_np`; older FreeBSD falls back to skipping symlink ACL writes. Unsupported ACL tags are silently skipped, which preserves robustness but can lose semantics.

## Test/Build Signals
The file is heavily gated by `ARCHIVE_ACL_FREEBSD` and optional NFSv4 support macros, so build coverage must include multiple FreeBSD configurations. Good signals include successful round-trip of trivial ACL elision, directory default ACL handling, and NFSv4 allow/deny/inheritance mapping on both fd-based and pathname-based paths.
