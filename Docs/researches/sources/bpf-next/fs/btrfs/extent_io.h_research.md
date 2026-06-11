# Research: sources/bpf-next/fs/btrfs/extent_io.h

Source group: `group-003535-9c4a2ae0abae`
Grouped report: `Docs/researches/groups/group-003535-9c4a2ae0abae_research.md`

## `sources/bpf-next/fs/btrfs/extent_io.h`
- Purpose: Public interface and core data definitions for Btrfs extent I/O and extent-buffer manipulation.
- Important symbols/configuration: `struct extent_buffer` is the central metadata-block cache object: logical start, length, folio geometry, runtime flags, direct-access pointer `addr`, refcount/RCU state, lock, and attached folios. `EXTENT_BUFFER_*` bits define lifecycle/state such as uptodate, dirty, tree ref, stale, writeback, unmapped, write error, zoned zeroout, and reading.
- Helpers: `num_extent_pages()` and `num_extent_folios()` abstract metadata block layout across normal and subpage cases. `get_eb_offset_in_folio()` and `get_eb_folio_index()` encode the critical offset math difference between page-sized and subpage metadata. Bitmap macros (`BIT_BYTE`, `BITMAP_*_MASK`) enforce byte-oriented, little-endian-safe bitmap access.
- API surface: Declares data I/O entry points (`btrfs_read_folio`, `btrfs_writepages`, `btrfs_readahead`), metadata I/O entry points (`alloc_extent_buffer`, `read_extent_buffer_pages`, `btree_writepages`), memory helpers (`read/write/copy/memzero extent_buffer`), extent state cleanup, writeback inhibition, and allocation helpers for page/folio arrays.
- Dependencies: Pulls in Linux MM/refcount/rbtree/list primitives and Btrfs-local message, ulist, and misc helpers. Depends on `fs.h` for filesystem-wide types and constants.
- Integration role: Defines the contract between `extent_io.c` and the rest of Btrfs. Any caller manipulating metadata blocks, dirtying them, reading them, or releasing folios uses this interface.
- Risks: Many inline helpers assume correctly initialized folio arrays and alignment. Misusing `EXTENT_BUFFER_UNMAPPED` or `get_eb_offset_in_folio()` would break subpage metadata access. The header exposes low-level primitives, so call ordering and lock expectations live mostly in implementation/comments rather than type safety.
- Study notes: Treat this header as the map for `extent_io.c`: first understand `struct extent_buffer`, then the folio-index/offset helpers, then the API groups for data I/O vs metadata I/O.
