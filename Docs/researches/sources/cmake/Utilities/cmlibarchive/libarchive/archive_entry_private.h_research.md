# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry_private.h

## Purpose
This internal header defines the actual storage layout behind `struct archive_entry`, plus helper node types for extended attributes, sparse file regions, and digests.

## Important APIs/Data Structures
The key types are `struct ae_xattr`, `struct ae_sparse`, `struct ae_digest`, and the full private `struct archive_entry`. The entry stores a back-pointer to `struct archive`, a lazily generated platform `stat` cache, a widened `aest` metadata block for timestamps/ids/device values, the `ae_set` bitmap tracking which fields are set, `archive_mstring` holders for textual metadata, encryption flags, Mac metadata, digest presence bits plus digest buffers, `struct archive_acl`, linked-list heads for xattrs and sparse regions, a cached `strmode` buffer, and symlink type metadata.

## Control Flow
This header does not implement logic, but it encodes the invariants that `archive_entry.c` and companion submodules rely on. The `stat_valid` flag controls cached `struct stat` regeneration. Device fields can be stored either as a native device code or broken-out major/minor components. `ae_set` distinguishes unset fields from zero-valued fields. Xattrs and sparse mappings are forward-linked lists with iterator cursors embedded in the entry itself.

## Dependencies
The file depends on `archive_acl_private.h` and `archive_string.h`, making it a nexus between metadata storage, ACL state, and string conversion support. It is guarded as internal-only by `__LIBARCHIVE_BUILD`.

## Integration Points
Every `archive_entry` implementation file depends on this layout: `archive_entry.c` for core metadata, `archive_entry_stat.c` for cached `stat`, `archive_entry_xattr.c` for xattr lists, `archive_entry_sparse.c` for sparse lists, and ACL helpers through the embedded `struct archive_acl`.

## Risks
This is ABI-sensitive inside libarchive even if not public. Any field-order or invariant change affects many translation units. The manual ownership model for `stat`, Mac metadata, xattrs, and sparse nodes requires callers to maintain cleanup discipline. The embedded iterator cursors mean iteration is not reentrant.

## Test/Build Signals
Build success across the entry-related translation units is the first signal. Runtime confidence comes from clone/clear/free tests, stat cache invalidation tests, xattr/sparse iteration tests, and mixed string/ACL metadata lifetimes.
