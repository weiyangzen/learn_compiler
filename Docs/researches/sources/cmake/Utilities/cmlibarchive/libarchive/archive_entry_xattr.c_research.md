# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry_xattr.c

## Purpose
This file implements storage and iteration for extended attributes attached to an `archive_entry`.

## Important APIs/Data Structures
The implementation uses the private linked-list node `struct ae_xattr` and exports `archive_entry_xattr_clear`, `archive_entry_xattr_add_entry`, `archive_entry_xattr_count`, `archive_entry_xattr_reset`, and `archive_entry_xattr_next`.

## Control Flow
`archive_entry_xattr_add_entry()` allocates a node, duplicates the attribute name, copies the value buffer, and prepends the node to `entry->xattr_head`. `archive_entry_xattr_clear()` walks the list and frees names, value buffers, and nodes. Counting is a linear traversal. Iteration uses `xattr_p` as an internal cursor: reset initializes it, and next returns the current triplet `(name, value, size)` before advancing. End-of-iteration returns `ARCHIVE_WARN` and null/zero outputs.

## Dependencies
The file depends on `archive_entry_private.h` for list storage and on `archive_private.h` for `__archive_errx()` allocation-failure handling.

## Integration Points
Xattrs are part of the broader `archive_entry` metadata object and are copied by `archive_entry_clone()`, freed by `archive_entry_clear()`, and consumed by archive formats that preserve extended attributes.

## Risks
Insertion prepends rather than appends, so iteration order is reverse chronological relative to insertion. Allocation failure for the node or name is fatal, but failure to allocate the value buffer merely records size zero, which can silently degrade stored xattrs. The iterator cursor is embedded in the entry and therefore not reentrant.

## Test/Build Signals
Good coverage includes clear/free correctness, ordering expectations, empty-value handling, and repeated reset/next iteration behavior.
