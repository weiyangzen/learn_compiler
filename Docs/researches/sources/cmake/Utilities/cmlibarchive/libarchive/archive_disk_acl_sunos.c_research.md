# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_disk_acl_sunos.c

## Purpose
This file is the Solaris/SunOS ACL adapter for libarchive. It translates Solaris POSIX.1e ACLs and optional Solaris NFSv4 ACE-based ACLs into libarchive's internal `archive_entry` ACL representation and back again.

## Important APIs/Data Structures
`acl_perm_map_t` defines permission/flag translations. `sunacl_get()` is a Solaris-specific helper that probes ACL entry counts and allocates enough memory for `aclent_t` or `ace_t` arrays. `sun_acl_is_trivial()` emulates FreeBSD-style triviality detection, especially for NFSv4 ACLs. `translate_acl()` decodes Solaris ACL arrays into `archive_entry` entries, and `set_acl()` emits a Solaris ACL buffer from `archive_acl` iteration. Exported entry points are `archive_read_disk_entry_setup_acls()` and `archive_write_disk_set_acls()`.

## Control Flow
The read path clears existing ACL state, resolves a path if needed, then attempts NFSv4 ACL retrieval first when supported. Trivial NFSv4 ACLs are detected by synthesizing expected owner/group/everyone ACE patterns from the file mode and comparing against the on-disk ACL. If no NFSv4 ACL is used, POSIX ACLs are fetched and optionally filtered as trivial. Translation then appends libarchive ACL entries. The write path serializes either combined POSIX.1e access/default ACLs or NFSv4 ACLs into Solaris syscall buffers and writes them through `facl()` or `acl()`.

## Dependencies
The implementation uses Solaris `<sys/acl.h>` interfaces and optionally ACE/NFSv4 constants. It depends on `archive_entry.h`, `archive_private.h`, and the disk read/write private headers for archive integration and error propagation.

## Integration Points
This code plugs into libarchive's disk reader and extractor layers. It feeds `archive_entry_acl_*` APIs and consumes `archive_acl_types()`/iteration during writeback.

## Risks
`sun_acl_is_trivial()` encodes Solaris-specific assumptions about what mode-equivalent ACLs look like; if kernel semantics shift, trivial filtering could hide meaningful ACLs. POSIX and NFSv4 handling are mutually exclusive in practice. Memory allocation and syscall count handling are manual, so the helper loop around `ENOSPC` is a key correctness point.

## Test/Build Signals
Important build signals are `ARCHIVE_ACL_SUNOS` and optional `ARCHIVE_ACL_SUNOS_NFS4`. Good runtime checks include trivial ACL suppression, Solaris combined access/default POSIX ACL emission, and ACE-based owner/group/everyone round-trips.
