# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_disk_private.h

## Purpose
This private header defines the shared internal state for libarchive’s disk-reading backends and declares the common helper functions used to enrich entries with path and ACL metadata.

## Important APIs / Data Structures
- `struct archive_read_disk`: the central per-reader state shared by POSIX and Windows implementations.
- Function pointer fields for directory-relative operations: `open_on_current_dir`, `tree_current_dir_fd`, and `tree_enter_working_dir`.
- Owner lookup hooks: `lookup_gname`, `cleanup_gname`, `lookup_uname`, `cleanup_uname`, plus their private data pointers.
- Matching and filtering hooks: `matching`, `excluded_cb_func`, `metadata_filter_func`, and corresponding client data.
- Declares `archive_read_disk_entry_setup_path()` and `archive_read_disk_entry_setup_acls()`.

## Control Flow
- There is no executable logic in this header, but it defines the state transitions that the implementation files depend on:
  - symlink mode and `follow_symlinks` are tracked centrally,
  - traversal state is stored in `tree`,
  - behavior flags in `flags` gate optional metadata collection,
  - owner lookup and metadata filtering callbacks are invoked by the platform implementations during header generation.

## Dependencies
- Includes `archive_platform_acl.h` because ACL support is part of the shared disk-reader contract.
- Forward-declares `struct tree` and `struct archive_entry`, leaving platform backends to define the actual tree-walker internals.
- Intended only for libarchive internals; it errors at compile time unless `__LIBARCHIVE_BUILD` is defined.

## Integration Points
- Included by `archive_read_disk_posix.c`, `archive_read_disk_windows.c`, and `archive_read_disk_entry_from_file.c`.
- Serves as the bridge between traversal code and metadata-enrichment code, especially through the directory-relative function pointers and behavior flags.
- Owner lookup replacement code in `archive_read_disk_set_standard_lookup.c` installs callbacks into this structure.

## Risks
- Because it centralizes shared state across two very different platform implementations, changing field semantics can break both backends simultaneously.
- Several fields are callback contracts rather than plain data, so ABI-like assumptions exist inside the vendored code even though this is a private header.
- The minimal declarations hide important lifecycle expectations; misuse of cleanup callbacks or tree-relative function pointers can lead to leaks or wrong-directory bugs.

## Test / Build Signals
- The `#error` guard is a build signal that this header must never leak into public or external compilation units.
- Any test that exercises POSIX and Windows disk readers indirectly validates that this shared structure still matches both implementations’ expectations.
