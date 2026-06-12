# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_disk_acl_darwin.c

## Purpose
`archive_disk_acl_darwin.c` adapts between libarchive's abstract ACL model and Darwin/macOS NFSv4-style ACL APIs. It is responsible for reading ACLs from disk into archive entries and writing abstract ACLs back onto filesystem objects.

## Important APIs/Data Structures
- File-local mapping type: `acl_perm_map_t { a_perm, p_perm }`.
- Static translation tables:
  `acl_nfs4_perm_map[]` for permission bits,
  `acl_nfs4_flag_map[]` for inheritance flags.
- Internal helpers:
  `translate_guid()` maps Darwin UUID qualifiers to uid/gid plus names.
  `add_trivial_nfs4_acl()` synthesizes owner/group/everyone ACEs from POSIX mode bits.
  `translate_acl()` converts Darwin ACL entries into libarchive ACL entries.
  `set_acl()` converts abstract libarchive ACLs into Darwin `acl_t` objects and applies them.
- Exported integration APIs:
  `archive_read_disk_entry_setup_acls()`,
  `archive_write_disk_set_acls()`.

## Control Flow
- On read:
  `archive_read_disk_entry_setup_acls()` resolves a usable path/fd, clears existing entry ACLs, fetches a Darwin extended ACL via `acl_get_*`, and passes it to `translate_acl()`.
  `translate_acl()` iterates Darwin ACL entries, keeps only allow/deny NFSv4 entries libarchive can represent, maps UUID qualifiers to user/group tags and names, translates flags/perms through lookup tables, and appends them to the archive entry.
  If any NFSv4 ACLs were found, `add_trivial_nfs4_acl()` adds synthesized owner@/group@/everyone@ entries mirroring the file mode because macOS does not expose those principals directly.
- On write:
  `archive_write_disk_set_acls()` only handles abstract ACLs that include NFSv4 type bits.
  `set_acl()` iterates the abstract ACL with `archive_acl_reset()`/`archive_acl_next()`, skips unsupported owner@/group@/everyone@ entries, creates Darwin ACL entries for user/group ACEs, maps names/IDs back to UUID qualifiers, transfers permission and flag bits, and applies the result with `acl_set_fd_np()` or `acl_set_link_np()`.

## Dependencies
- Compiled only when `ARCHIVE_ACL_DARWIN` is enabled.
- Uses Darwin-specific headers and APIs: `membership.h`, `sys/acl.h`, `acl_get_flagset_np`, `acl_get_perm_np`, `mbr_uuid_to_id`, `mbr_uid_to_uuid`, `mbr_gid_to_uuid`.
- Depends on internal libarchive headers: `archive_entry.h`, `archive_private.h`, `archive_read_disk_private.h`, `archive_write_disk_private.h`.

## Integration Points
- Reading path integrates with `archive_read_disk` traversal and entry population.
- Writing path integrates with `archive_write_disk` extraction logic.
- The module depends on the abstract ACL iteration API from `archive_acl.c` and uses read-disk/write-disk name lookup helpers to resolve uid/gid names.

## Risks
- Darwin cannot represent all abstract principals symmetrically; owner@, group@, and everyone@ are synthesized on read and skipped on write, which makes round-tripping nuanced.
- The code only supports NFSv4 ACL types here; unsupported ACL types return failure.
- ACL application downgrades filesystem `EOPNOTSUPP` to success, which is pragmatic but can hide that metadata was not restored on unsupported filesystems.
- UUID/name/id translation failures silently skip some entries during read/write rather than always hard-failing.

## Test/Build Signals
- Entire file is behind `#if ARCHIVE_ACL_DARWIN`, so it is platform-conditional.
- `HAVE_DECL_ACL_SYNCHRONIZE` guards show compatibility handling for older macOS ACL APIs.
- Error reporting uses `archive_set_error()` with `ARCHIVE_WARN`/`ARCHIVE_FAILED`, which gives filesystem ACL tests clear downgrade behavior to assert against.
