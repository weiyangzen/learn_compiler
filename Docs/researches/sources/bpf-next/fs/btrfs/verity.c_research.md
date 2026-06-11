# Research: sources/bpf-next/fs/btrfs/verity.c

Source group: `group-003548-403150f49bef`
Grouped report: `Docs/researches/groups/group-003548-403150f49bef_research.md`

## `sources/bpf-next/fs/btrfs/verity.c`
Purpose: implements Btrfs support for `fs-verity`, including storage of verity descriptors and Merkle tree blocks in dedicated B-tree item types and wiring them into `struct fsverity_operations`.

Important symbols/configuration: `MERKLE_START_ALIGN` and `merkle_file_pos()` define the synthetic past-EOF cache location for Merkle pages. `drop_verity_items()` / `btrfs_drop_verity_items()` delete descriptor or Merkle items. `write_key_bytes()` and `read_key_bytes()` are generic helpers for chunked item IO, using 2 KiB inserts and sequential reads across leaves/items. `del_orphan()`, `rollback_verity()`, `finish_verity()`, `btrfs_begin_enable_verity()`, and `btrfs_end_enable_verity()` implement the enable-verity transaction/orphan/rollback protocol. `btrfs_get_verity_descriptor()` validates and returns the stored descriptor. `btrfs_read_merkle_tree_page()` populates page cache from `BTRFS_VERITY_MERKLE_ITEM_KEY` items. `btrfs_write_merkle_tree_block()` persists Merkle blocks. `btrfs_verityops` publishes the VFS hook table.

Dependencies: kernel fs-verity interfaces, page cache/folio APIs, Btrfs transactions/orphans/inode updates/item helpers, and the on-disk `btrfs_verity_descriptor_item` layout from other headers.

Integration role: bridges generic fs-verity enable/read flows with Btrfs-specific metadata storage. It preserves normal file `i_size` semantics by keeping verity metadata out of the file data stream while still caching Merkle pages via synthetic offsets.

Risks: error handling is subtle. Many operations open many single-item transactions; partial progress is cleaned up with orphan-based rollback, but rollback failures escalate to filesystem error handling. `btrfs_begin_enable_verity()` currently returns `0` unconditionally after ending the transaction, even if `btrfs_orphan_add()` failed, which is notable. Descriptor validation only checks reserved fields and `INT_MAX` size bound. Merkle caching must avoid overflow in past-EOF index math.

Study notes: the most important conceptual split is storage vs caching: descriptor/Merkle bytes live in B-tree items, but Merkle pages are cached in the inode mapping beyond EOF because fs-verity expects page-based access. Read the enable flow in order: cleanup old items, add orphan + in-progress bit, stream Merkle blocks, write descriptor, set inode RO verity flag, clear orphan/in-progress, set fs compat RO bit.
