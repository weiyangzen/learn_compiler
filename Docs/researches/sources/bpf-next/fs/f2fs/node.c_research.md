# Research: sources/bpf-next/fs/f2fs/node.c

Source group: `group-003580-e384b68b06ae`
Grouped report: `Docs/researches/groups/group-003580-e384b68b06ae_research.md`

## `sources/bpf-next/fs/f2fs/node.c`

Purpose: implements F2FS node/NAT/free-nid management, node page cache I/O, dnode traversal/allocation/truncation, fsync node tracking, checkpoint flushing of NAT state, and parts of recovery support for inode/xattr/node metadata.

Important symbols/configuration:
- Slab caches: `nat_entry_slab`, `free_nid_slab`, `nat_entry_set_slab`, `fsync_node_entry_slab`.
- NAT cache and dirtying: `__alloc_nat_entry()`, `__init_nat_entry()`, `cache_nat_entry()`, `set_node_addr()`, `f2fs_flush_nat_entries()`.
- Free nid lifecycle: `add_free_nid()`, `remove_free_nid()`, `f2fs_build_free_nids()`, `f2fs_alloc_nid()`, `f2fs_alloc_nid_done()`, `f2fs_alloc_nid_failed()`.
- Node traversal/allocation: `get_node_path()`, `f2fs_get_dnode_of_data()`, `f2fs_new_node_folio()`, `f2fs_get_node_folio()`, `f2fs_ra_node_page()`.
- Truncation/removal: `truncate_node()`, `truncate_dnode()`, `truncate_nodes()`, `f2fs_truncate_inode_blocks()`, `f2fs_remove_inode_page()`.
- Writeback/fsync: `__write_node_folio()`, `f2fs_fsync_node_pages()`, `f2fs_sync_node_pages()`, `f2fs_wait_on_node_pages_writeback()`, `f2fs_node_aops`.
- Recovery helpers in this file: inline xattr/xattr node/inode page restore, node summary reconstruction.
- Memory-throttle logic: `f2fs_available_free_memory()` gates cache growth per component.

Dependencies:
- Strongly coupled to `node.h`, `segment.h`, `iostat.h`, extent caches, checkpoint state, journal/cursum management, address-space operations, and F2FS validity/error handlers.
- Uses radix trees, folios, writeback APIs, block allocator state, NAT bitmaps, and checkpoint journal_rwsem ordering.

Integration role:
- Core metadata engine for node addressing and NAT translation.
- Supplies nid allocation used by `namei.c` inode creation and by recovery paths.
- Supplies node page read/writeback hooks used by page cache and checkpoint/fsync flows.
- Maintains the bridge between logical node ids and on-disk NAT/current-segment journal state.

Risks:
- Locking is complex: `nat_tree_lock`, `nat_list_lock`, `nid_list_lock`, `build_lock`, `journal_rwsem`, `node_write`, and folio locks all interact. Many comments encode deadlock-avoidance constraints.
- `f2fs_get_node_info()` retries around `nat_tree_lock` and `journal_rwsem` contention to avoid blocking checkpoint; subtle starvation/performance behavior depends on those conditions.
- Free nid discovery merges NAT pages, free-nid bitmaps, and current journal state; stale or duplicated free nid handling is explicitly guarded but easy to regress.
- `set_node_addr()` and NAT dirty state transitions are correctness-critical for checkpoint, fsync, and recovery.
- Many error paths escalate to `SBI_NEED_FSCK`/`f2fs_handle_error()`, showing this file is a primary corruption boundary.

Study notes:
- Read in layers: first `node.h` layout helpers, then `f2fs_get_node_info()`/NAT cache, then nid allocation, then dnode traversal, then writeback.
- `f2fs_get_dnode_of_data()` is the central logical-to-physical metadata walker; many higher-level operations depend on it.
- `__write_node_folio()` is the key persistence path tying footer marks, NAT updates, fsync bookkeeping, and iostat together.
