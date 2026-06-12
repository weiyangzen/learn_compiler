# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry.c

## Purpose
This is the main implementation of libarchive's `archive_entry` object. It provides lifecycle management, scalar metadata accessors, multibyte/wide-string name handling, device-number normalization, file flag text parsing/formatting, encryption flags, Mac metadata storage, digest storage, and the public wrappers around ACL handling.

## Important APIs/Data Structures
The file operates on the private `struct archive_entry` defined in `archive_entry_private.h`. Key APIs include `archive_entry_new2`, `archive_entry_clear`, `archive_entry_clone`, all getter/setter families for timestamps, ids, paths, links, mode, size, and source path, plus ACL wrappers such as `archive_entry_acl_add_entry`, `archive_entry_acl_next`, `archive_entry_acl_to_text`, and digest helpers `archive_entry_digest`/`archive_entry_set_digest`. Internally it uses `archive_mstring_*` for charset-aware storage and `archive_acl_*` for ACL state. `FIX_NS` normalizes timestamp seconds/nanoseconds pairs.

## Control Flow
Lifecycle starts with zeroed allocation in `archive_entry_new2()`. `archive_entry_clear()` releases all owned variable-sized state, resets symlink type, and zeroes the struct. `archive_entry_clone()` performs a deep copy of strings, ACLs, xattrs, sparse entries, digests, and Mac metadata. Getter paths are mostly direct field reads, but string getters attempt locale/UTF-8/wide conversions through `archive_mstring`; pathname getters explicitly fall back from multibyte to UTF-8 on `EILSEQ`. Setter paths invalidate the cached `struct stat` when scalar metadata changes and maintain bitmaps in `ae_set` to distinguish set vs unset fields. Link setters preserve the invariant that the shared link-name storage is interpreted as either hardlink or symlink, not both. The ACL section is mostly a façade over `archive_acl_*`, including deprecated text APIs kept for ABI compatibility. The tail of the file also implements file-flags text parsing/formatting.

## Dependencies
This implementation depends on `archive_acl_private.h`, `archive_entry_locale.h`, `archive_entry_private.h`, and platform macros for `major`, `minor`, and `makedev`. It also relies on `archive_private.h` for fatal allocation handling.

## Integration Points
Every format reader/writer and disk layer that manipulates metadata goes through this file's APIs. The cached `struct stat` produced by `archive_entry_stat()` and the ACL/xattr/sparse submodules are all attached to the same core entry object.

## Risks
This file is stateful and bitmask-driven, so stale `stat_valid` or `ae_set` transitions would be subtle regressions. Link handling is especially easy to misuse because hardlinks and symlinks share storage. Charset conversion failures intentionally surface as `NULL`, which callers must treat as either unset or conversion-failed. Deprecated ACL text APIs still allocate internal buffers and therefore remain maintenance-sensitive.

## Test/Build Signals
The strongest signals are round-trip tests covering clone/clear behavior, path and owner-name conversions across encodings, device major/minor reconstruction, timestamp normalization with negative nanoseconds, link-state transitions, ACL text compatibility flags, and digest storage for all supported algorithms.
