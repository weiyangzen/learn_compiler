## `sources/bpf-next/fs/xfs/libxfs/xfs_da_btree.c`
- Purpose: core implementation of XFS directory/attribute DA Btree operations: state allocation, node header translation, buffer verification, lookup descent, split/join/rebalance, sibling link maintenance, and inode block grow/shrink helpers.
- Important symbols: `xfs_da_state_{alloc,free,reset}`, `xfs_da3_node_hdr_{from,to}_disk`, `xfs_da3_node_{read,create,split,rebalance,add,remove,unbalance}`, `xfs_da3_{split,join,root_split,root_join}`, `xfs_da3_node_lookup_int`, `xfs_da3_fixhashpath`, `xfs_da_{grow,shrink}_inode`, `xfs_da_hashname`.
- Dependencies: tightly coupled to `xfs_da_format.h` on-disk layouts, `xfs_da_btree.h` state/geometry, dir leaf helpers (`xfs_dir2_leaf*`), attr leaf helpers (`xfs_attr3_leaf*`), transaction/buffer APIs, and mount geometry (`m_dir_geo`, `m_attr_geo`). Verifier logic switches between v2/v3 node/leaf formats by magic number and `xfs_has_crc`.
- Integration role: this is the shared “middle layer” between generic directory/attr callers and format-specific leaf code. Directory code uses it for hash-tree navigation and structural updates; attr code reuses the same node machinery and mapping/buffer helpers.
- Risks: correctness depends on exact hash ordering, sibling pointer maintenance, and `state->path` / `altpath` bookkeeping across splits and joins; error handling often escalates to sick-metadata marking and corruption returns. `__xfs_da3_node_remove` propagates `btree[index - 1]` as the new hash, so callers must avoid invalid “remove only/first entry” contexts unless higher-level logic guarantees safety.
- Study notes: read in this order: verifiers/buf ops, `xfs_da3_node_lookup_int`, split path (`xfs_da3_split` through `xfs_da3_root_split`), join path (`xfs_da3_join` through `xfs_da3_root_join`), then inode mapping helpers. The v2/v3 header abstraction is central to understanding the whole file.

## `sources/bpf-next/fs/xfs/libxfs/xfs_da_btree.h`
- Purpose: public interface and core in-memory types for DA Btree operations shared by directory and attribute code.
- Important symbols: `struct xfs_da_geometry`, `struct xfs_da_args`, `struct xfs_da_state{,_path,_blk}`, `struct xfs_da3_icnode_hdr`, `enum xfs_dacmp`, op flags such as `XFS_DA_OP_{JUSTCHECK,ADDNAME,OKNOENT,CILOOKUP,LOGGED}`.
- Dependencies: includes `xfs_da_format.h` concepts implicitly via types like `xfs_dablk_t`, `xfs_da_node_entry`; consumed by dir/attr/node code and buffer verification code.
- Integration role: defines the contract for all higher-level directory/attr operations to pass geometry, transaction, fork selection, hash/name inputs, and lookup results through a single argument object.
- Risks: `xfs_da_args` is mutable scratch state as well as input, so fields like `blkno`, `index`, `value`, `cmpresult`, and remote-attr tracking can be overwritten across calls. `xfs_da_state` path depth is capped by `XFS_DA_NODE_MAXDEPTH`; callers rely on that fixed bound being sufficient.
- Study notes: `xfs_da_geometry` explains almost all address math used elsewhere; `xfs_da_args` explains how lookup/add/remove/replace share one call shape; `XFS_DA_LOGRANGE` is the standard logging helper used throughout metadata update code.

## `sources/bpf-next/fs/xfs/libxfs/xfs_da_format.h`
- Purpose: on-disk format definitions for DA nodes, directory blocks/leaves/free blocks, and attribute leaf/remote-value structures, including both legacy and CRC-enabled variants.
- Important symbols: magic numbers (`XFS_DA_NODE_MAGIC`, `XFS_DA3_NODE_MAGIC`, `XFS_DIR2/3_*`, `XFS_ATTR*_LEAF_MAGIC`), `struct xfs_da_blkinfo` / `xfs_da3_blkinfo`, node headers and entries, directory shortform/data/leaf/free layouts, attribute leaf layouts, and remote attr header `xfs_attr3_rmt_hdr`.
- Dependencies: this header is the ABI foundation for `xfs_da_btree.c`, `xfs_dir2*.c`, attr code, verifiers, and logging/checksum code. Many helpers assume these exact offsets and embedded-header relationships.
- Integration role: standardizes the v2/v3 on-disk layouts so higher layers can branch mostly on magic values while reusing common tree logic.
- Risks: this file is ABI-critical. The comments around flex-array conversions in `xfs_attr_leaf_entsize_{local,remote}` show that padding rules are encoded into disk format; changing struct definitions without preserving those formulas would silently corrupt interoperability. Endianness, packed structs, and checksum offsets are all significant.
- Study notes: the most important concepts are: shared `blkinfo` prefix for sibling links, v3 verification fields added without changing tree semantics, directory space partitioning (`DATA/LEAF/FREE`), and attribute leaf storage growing from opposite ends of the block.

## `sources/bpf-next/fs/xfs/libxfs/xfs_defer.c`
- Purpose: generic deferred-operations engine for XFS transactions, handling intent/done log items, transaction rolling, paused work, recovery capture, and resource carry-forward across rolls.
- Important symbols: `struct xfs_defer_pending` cache, `xfs_defer_create_{intent,intents,done}`, `xfs_defer_finish_{one,noroll}`, `xfs_defer_trans_roll`, `xfs_defer_relog`, `xfs_defer_{add,cancel,move}`, capture/recovery helpers, and the barrier defer type `xfs_barrier_defer_type`.
- Dependencies: depends on transaction/log infrastructure, inode/buffer log items, and per-operation callback tables from `xfs_defer.h`. It also initializes caches for rmap/refcount/bmap/extfree/attr/exchmaps deferred item types.
- Integration role: central scheduler for metadata work that cannot complete in one transaction because of locking order or reservation limits. Other subsystems enqueue work here and provide callbacks for logging, finishing, relogging, cancellation, and recovery replay.
- Risks: correctness depends on exact intent/done ordering across transaction rolls, especially the `-EAGAIN` continuation protocol in `xfs_defer_finish_one`. Held-resource preservation is bounded by fixed array sizes, and exceeding them is treated as corruption. The barrier type intentionally cannot finish work; it only separates adjacent deferred batches. Visible code also has a small trace-side oddity in `xfs_defer_add_barrier`, where the newly allocated `dfp` is not assigned before tracing.
- Study notes: the big block comment is the design document. Follow that with `xfs_defer_finish_noroll`, then `xfs_defer_finish_one`, then the capture/continue path for log recovery. This file is orchestration, not the actual metadata mutation logic.

## `sources/bpf-next/fs/xfs/libxfs/xfs_defer.h`
- Purpose: type definitions and API for the deferred-operations framework.
- Important symbols: `struct xfs_defer_pending`, `struct xfs_defer_op_type`, `struct xfs_defer_resources`, `struct xfs_defer_capture`, pause flag `XFS_DEFER_PAUSED`, helper `xfs_defer_add_item`, and the exported defer-type descriptors.
- Dependencies: consumed by all deferred-work producers and by recovery code; relies on transaction, inode, buffer, and log-item types defined elsewhere.
- Integration role: the callback table in `xfs_defer_op_type` is the plug-in boundary between the generic engine and concrete work types such as bmap, rmap, refcount, extfree, attr, and exchmaps.
- Risks: implementers must supply consistent callback behavior, especially for `finish_item`, `recover_work`, and `relog_intent`. Resource limits (`XFS_DEFER_OPS_NR_INODES`, `XFS_DEFER_OPS_NR_BUFS`) are architectural constraints, not soft hints.
- Study notes: this header is best read alongside `xfs_defer.c`; it defines the protocol but not the sequencing rules. The pause/unpause API explains how deferred items can intentionally survive multiple rolls.

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2.c`
- Purpose: top-level directory operations layer for v2/v3 directories: mount-time geometry setup, format dispatch, generic lookup/create/remove/replace, hash/compare policy, and high-level child/rename/exchange helpers.
- Important symbols: `xfs_da_mount` / `xfs_da_unmount`, `xfs_dir2_format`, `xfs_dir_{create,lookup,remove,replace}_args`, `xfs_dir_{create,add,remove,exchange,rename}_child*`, `xfs_dir2_hashname`, `xfs_dir2_compname`, `xfs_mode_to_ftype`, and the special names `xfs_name_dot` / `xfs_name_dotdot`.
- Dependencies: relies on `xfs_da_btree` geometry and hash helpers, format-specific dir backends (`sf`, `block`, `leaf`, `node`), inode/link-count helpers, parent-pointer xattr helpers, AG/ialloc helpers, and optional live hooks under `CONFIG_XFS_LIVE_HOOKS`.
- Integration role: this is the directory-facing API layer that converts VFS-like operations into whichever on-disk directory format currently applies, while also coordinating inode timestamps, link counts, parent pointers, and rename semantics.
- Risks: rename/exchange paths combine dirent edits, `..` rewrites, link count updates, whiteout handling, and parent-pointer maintenance, so ordering is critical. `xfs_dir2_format` infers storage format from inode fork format plus extent layout; corruption in those metadata can misroute operations. Case-insensitive mode changes both hashing and compare semantics.
- Study notes: understand `xfs_da_mount` first because it computes all geometry used elsewhere. Then read `xfs_dir2_format`, followed by the generic CRUD wrappers, then the child/rename helpers, which are the highest-level directory mutation flows shown here.

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2.h`
- Purpose: public directory API plus geometry/address conversion helpers for directory data structures.
- Important symbols: `enum xfs_dir2_fmt`, generic operations (`xfs_dir_{init,createname,lookup,removename,replace,canenter}`), conversion helpers (`xfs_dir2_{byte,db,da,dataptr}_*`), hook interfaces, and `struct xfs_dir_update`.
- Dependencies: includes both `xfs_da_format.h` and `xfs_da_btree.h`, so it bridges on-disk structure definitions with the shared Btree argument/state layer.
- Integration role: exposes both high-level directory interfaces and low-level arithmetic used by block/leaf/node implementations to translate between bytes, directory blocks, DA blocks, and dataptrs.
- Risks: almost all helpers assume a correctly initialized `xfs_da_geometry`; wrong `blklog/fsblog/blksize` values would skew every offset calculation. The optional hook API is compiled away when live hooks are disabled, so callers must not rely on side effects there.
- Study notes: the conversion helpers are foundational for interpreting all dir2 block code. The ASCII-CI helpers also matter because they change hash and compare behavior without changing on-disk name bytes.

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_block.c`
- Purpose: implementation of single-block directory format operations: verification, initialization, lookup, add/remove/replace, and conversions between shortform, block, and leaf representations.
- Important symbols: `xfs_dir_startup`, `xfs_dir3_block_buf_ops`, `xfs_dir3_block_{read,init}`, `xfs_dir2_block_{addname,lookup,removename,replace}`, `xfs_dir2_block_need_space`, `xfs_dir2_block_compact`, `xfs_dir2_leaf_to_block`, `xfs_dir2_sf_to_block`.
- Dependencies: uses directory geometry from `xfs_dir2.h`, data-block helpers (`xfs_dir2_data_*`, `xfs_dir3_data_*`), DA buffer/grow/shrink helpers, and mount/inode transaction infrastructure. It shares name hashing via `xfs_da_hashname`.
- Integration role: this is the concrete backend for directories that fit in one dirblock. Higher-level code dispatches here when `xfs_dir2_format` returns `XFS_DIR2_FMT_BLOCK`.
- Risks: free-space accounting is intricate because data entries grow upward and leaf/tail metadata grow downward in the same block. Stale leaf reuse and compaction (`xfs_dir2_block_need_space`, `xfs_dir2_block_compact`) are easy places for off-by-one or logging bugs. Lookup does binary search on hash then linear scan through duplicates, so correctness depends on stable hash ordering and exact name comparison.
- Study notes: read `xfs_dir3_block_verify` first, then `xfs_dir2_block_lookup_int`, then `xfs_dir2_block_addname`. The conversion routines (`leaf_to_block`, `sf_to_block`) are valuable for understanding how the same logical directory content is repacked across formats.
