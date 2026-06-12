# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry.h

## Purpose
This header is the public contract for libarchive's metadata object, `struct archive_entry`. It defines the ABI-visible scalar types, file-type constants, ACL constants, digest identifiers, sparse/xattr/linkresolver APIs, and the getter/setter surface consumers use to inspect or construct archive metadata.

## Important APIs/Data Structures
The file forward-declares `struct archive_entry`, `struct archive`, `struct archive_acl`, and `struct archive_entry_linkresolver`. It defines portable integer aliases such as `la_int64_t` and `la_ssize_t`, file-type constants like `AE_IFREG` and `AE_IFDIR`, symlink type constants, digest ids, ACL permission/type/tag/style constants, and the full public function list for entry lifecycle, metadata access, ACLs, xattrs, sparse files, stat copy/emit, and hardlink resolution.

## Control Flow
As a header, it does not execute logic, but it encodes the expected usage flow. Callers allocate with `archive_entry_new()`/`new2()`, populate fields through setters or bulk `archive_entry_copy_stat()`, inspect through getters, optionally iterate ACL/xattr/sparse lists via reset/next APIs, and free with `archive_entry_free()`. The hardlink resolver section documents a distinct state machine: create resolver, set strategy from archive format, feed entries through `archive_entry_linkify()`, then drain deferred entries.

## Dependencies
The header intentionally avoids internal `HAVE_*` configuration macros and instead uses platform/compiler macros only where needed for ABI types and visibility. It includes system types, `stdint.h`, `stddef.h`, and on Windows `windows.h`.

## Integration Points
This is the boundary between libarchive internals and external consumers such as CMake's vendored libarchive usage. It also defines the expectations that the private implementation files must satisfy, including deprecated APIs preserved for compatibility.

## Risks
Because this is public ABI, seemingly small type changes have compatibility consequences. The header already contains version-gated transition notes for libarchive 4.0 around `time_t`, `dev_t`, `mode_t`, and inode typing. Consumers must also understand that string getters may return `NULL` on conversion failure, not only when unset.

## Test/Build Signals
Useful build signals are successful compilation on Unix and Windows, shared-library visibility correctness, and compatibility of deprecated macros/APIs. Runtime signals come from API conformance tests that exercise ACL constants, sparse iteration, xattr iteration, and linkresolver behavior exactly as described in the comments.
