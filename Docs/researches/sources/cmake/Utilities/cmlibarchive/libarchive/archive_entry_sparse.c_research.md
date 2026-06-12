# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry_sparse.c

## Purpose
This file implements sparse-file extent storage and iteration for `archive_entry`.

## Important APIs/Data Structures
It operates on the private linked-list type `struct ae_sparse` and exports `archive_entry_sparse_clear`, `archive_entry_sparse_add_entry`, `archive_entry_sparse_count`, `archive_entry_sparse_reset`, and `archive_entry_sparse_next`.

## Control Flow
`archive_entry_sparse_add_entry()` validates offsets and lengths before appending a new sparse region. It rejects negative values, integer overflow, extents beyond the logical file size, and overlapping extents. If a new extent exactly touches the current tail, it coalesces by extending the previous length rather than allocating another node. `archive_entry_sparse_count()` walks the list, but also performs a semantic cleanup: if there is exactly one region covering the whole file, the file is not treated as sparse and the list is cleared. Iteration uses an internal cursor set by `archive_entry_sparse_reset()` and advanced by `archive_entry_sparse_next()`.

## Dependencies
The file depends on `archive_entry_private.h` for the linked-list storage and on `archive_entry_size()` from the main entry API for bounds validation.

## Integration Points
Sparse extents are attached to `archive_entry` and later consumed by archive formats that can represent sparse files. Clone and clear operations in `archive_entry.c` interact with this list.

## Risks
The implementation assumes extents are added in nondecreasing order; out-of-order insertion is rejected rather than reordered. The cursor-based iteration is stateful and not thread-safe per entry. The single-full-file optimization mutates state during counting, which callers may not expect if they treat `count` as read-only.

## Test/Build Signals
Important checks include overlap rejection, adjacency coalescing, full-file sparse suppression, and correct iteration/reset behavior over zero, one, and many extents.
