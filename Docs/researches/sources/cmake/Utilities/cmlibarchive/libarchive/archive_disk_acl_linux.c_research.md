# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_disk_acl_linux.c

## Purpose
This file adapts Linux ACL facilities to libarchive's portable ACL abstraction. It supports classic POSIX.1e ACLs through libacl and optionally richer NFSv4-like semantics through richacl. The file is responsible for discovering ACLs on disk, translating them into `archive_entry` ACL entries, and emitting them back during extract/write-disk operations.

## Important APIs/Data Structures
The central mapping type is `acl_perm_map_t`, used for both POSIX and richacl permission/flag translation tables. `translate_acl()` converts POSIX ACLs into `archive_entry` ACL entries. `translate_richacl()` performs the richer Linux richacl to libarchive translation, including allow/deny entry types and special principals. The public integration points are `archive_read_disk_entry_setup_acls()` and `archive_write_disk_set_acls()`. The write side uses `set_acl()` for POSIX ACLs and `set_richacl()` for richacl-backed NFSv4-style data.

## Control Flow
The read path first ensures it has a usable path when needed, clears any previous entry ACL state, then prefers richacl retrieval if that feature is compiled in. `richacl_equiv_mode()` is used to suppress trivial ACLs. If no richacl is consumed, the code reads access ACLs and directory default ACLs via libacl and translates them with `translate_acl()`. The write path examines `archive_acl_types()`: NFSv4-style entries are written through richacl when available, otherwise POSIX.1e access/default ACLs are emitted through libacl. Unsupported-filesystem errors are tolerated.

## Dependencies
Build-time behavior depends on `ARCHIVE_ACL_LIBACL` and `ARCHIVE_ACL_LIBRICHACL`, along with headers such as `<acl/libacl.h>`, `<sys/acl.h>`, and `<sys/richacl.h>`. The module uses `archive_entry.h`, disk read/write private headers, and archive error helpers. Name lookup for numeric qualifiers is delegated to `archive_read_disk_uname()` and `archive_read_disk_gname()`.

## Integration Points
This file sits in the disk metadata layer of libarchive. It feeds `archive_entry` ACL lists used later by archive writers and extractors, and it consumes `archive_acl` lists prepared elsewhere by format readers or user code.

## Risks
Semantics differ materially between POSIX ACLs and richacl. If both are compiled, read/write behavior prefers richacl for NFSv4-style data and libacl for POSIX.1e data, so mixed expectations can be confusing. Symlink ACL handling is conservative and often skipped. The code silently ignores unsupported principals or entry types in some branches to preserve forward progress.

## Test/Build Signals
The major build signal is matrix coverage across `ARCHIVE_ACL_LIBACL`, `ARCHIVE_ACL_LIBRICHACL`, and both enabled together. Runtime validation should cover trivial ACL suppression, directory default ACLs, richacl allow/deny translation, and fd-vs-pathname operation.
