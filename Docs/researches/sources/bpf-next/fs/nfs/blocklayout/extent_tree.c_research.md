# Research: sources/bpf-next/fs/nfs/blocklayout/extent_tree.c

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/blocklayout/extent_tree.c`
- Purpose: maintains read-only/read-write pNFS block extents in rbtrees, supports overlap-aware insertion/removal/splitting/merging, and encodes dirty extents for `LAYOUTCOMMIT`.
- Important symbols: `ext_tree_insert()`, `ext_tree_remove()`, `ext_tree_lookup()`, `ext_tree_mark_written()`, `ext_tree_prepare_commit()`, and `ext_tree_mark_committed()`; merge policy is centralized in `ext_can_merge()`.
- Dependencies: Linux rbtree/list primitives, NFS deviceid refcounting (`nfs4_get_deviceid`, `nfs4_put_deviceid_node`), XDR encoders, and `pnfs_block_layout` state such as `bl_ext_ro`, `bl_ext_rw`, `bl_ext_lock`, `bl_scsi_layout`, and `bl_lwb`.
- Integration role: this is the in-memory layout-state engine for block layouts, tracking what ranges are readable, writable, invalid, written, or being committed, and converting that state into layoutcommit payloads.
- Risks: mutation paths allocate with `GFP_ATOMIC` (`__ext_tree_remove()`, `ext_tree_split()`, split branch in `ext_tree_insert()`), so memory pressure can turn logical updates into failures; `ext_tree_lookup()` returns a shallow copy containing a raw `be_device` pointer with no extra refcount; `ext_tree_encode_commit()` can set `ret = -ENOSPC` before any extent is encoded, leaving `be_prev` potentially uninitialized when computing `lastbyte`.
- Study notes: RO and RW extents are kept in separate trees by state class; `EXTENT_WRITTEN` and `EXTENT_COMMITTING` are tag transitions on `PNFS_BLOCK_INVALID_DATA` extents rather than separate states.
