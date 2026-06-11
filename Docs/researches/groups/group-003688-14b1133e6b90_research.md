## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_data.c`
- Purpose: implements XFS dir2/dir3 data-block mechanics for directory entry storage, free-space tracking, block initialization, logging, and buffer verification for both pure data blocks and block-format directories.
- Important symbols/configuration: `xfs_dir2_data_bestfree_p` abstracts v2 vs v3 header layout; `xfs_dir2_data_entry_tag_p`, `xfs_dir2_data_get_ftype`, `xfs_dir2_data_put_ftype` handle per-entry trailer metadata; `__xfs_dir3_data_check` is the main structural verifier; `xfs_dir3_data_buf_ops` / readahead ops wire buffer magic, CRC, and verifier callbacks; `xfs_dir2_data_make_free`, `xfs_dir2_data_use_free`, `xfs_dir2_data_freescan`, `xfs_dir2_data_freeinsert` maintain the 3-slot `bestfree` summary.
- Dependencies: heavily tied to `xfs_mount` feature bits (`xfs_has_crc`, `xfs_has_ftype`), directory geometry (`m_dir_geo`), transaction logging (`xfs_trans_log_buf`), DA buffer IO, and leaf/block helpers such as `xfs_dir2_block_tail_p`, `xfs_dir2_hashname`, `xfs_dir3_data_end_offset`.
- Integration role: this is the low-level allocator/editor used by block, leaf, and node directory formats when adding/removing entries; `xfs_exchmaps.c` also reuses directory conversion helpers indirectly.
- Risks: correctness depends on synchronized updates between unused regions, tail tags, and `bestfree`; `needscan`/`needlog` fast paths are subtle and corruption-sensitive; verifier logic assumes no overlapping free regions and strict leaf/hash consistency for block-format directories.
- Study notes: trace the lifecycle `xfs_dir3_data_init` -> `xfs_dir2_data_use_free`/`make_free` -> `xfs_dir2_data_log_*`; pay attention to how block-format directories share the same data verifier but terminate entry scanning at `xfs_dir3_data_end_offset`.

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_leaf.c`
- Purpose: manages single-leaf directory format (`leaf1`) and leaf blocks used by node format (`leafn`), including header translation, verification, insertion/removal, stale-entry compaction, and conversions between block, leaf, and node forms.
- Important symbols/configuration: `xfs_dir2_leaf_hdr_from_disk` / `_to_disk` normalize v2/v3 headers into `xfs_dir3_icleaf_hdr`; `xfs_dir3_leaf_verify` and buf ops enforce structure and CRC checks; `xfs_dir2_leaf_addname`, `xfs_dir2_leaf_lookup`, `xfs_dir2_leaf_removename`, `xfs_dir2_leaf_replace` implement leaf-format operations; `xfs_dir3_leaf_find_entry`, `xfs_dir3_leaf_compact`, `xfs_dir3_leaf_compact_x1` manage stale slots; `xfs_dir2_block_to_leaf` and `xfs_dir2_node_to_leaf` handle format transitions.
- Dependencies: uses data-block routines from `xfs_dir2_data.c`, free/bmap routines from node code, DA geometry, and transaction buffer logging. CRC-aware behavior depends on `xfs_has_crc`.
- Integration role: sits between pure block directories and multi-block node directories; leaf1 carries the bests table inline, while leafn is the searchable leaf level of the dir/attr btree.
- Risks: stale-count bookkeeping must match actual `NULL_DATAPTR` entries; bests-table space calculations are tight; conversion paths assume earlier compaction or stale cleanup and can corrupt layout if count/tail math drifts.
- Study notes: follow `xfs_dir2_leaf_addname` for the whole policy stack: hash search, bests selection, optional compact, data-block allocation/update, then leaf-entry insertion.

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_node.c`
- Purpose: implements multi-block node-format directory operations, especially freespace blocks, leafn split/join/rebalance, node-format add/lookup/remove/replace, and conversions between leaf and node.
- Important symbols/configuration: `xfs_dir2_db_to_fdb` / `_fdindex` map data blocks to freespace blocks; `xfs_dir3_free_buf_ops` and `xfs_dir3_free_header_check` verify free blocks; `xfs_dir2_leaf_to_node` externalizes leaf1 bests into a free block; `xfs_dir2_leafn_lookup_int`, `_add`, `_remove`, `_split`, `_toosmall`, `_unbalance` manipulate leafn state; `xfs_dir2_node_addname`, `_lookup`, `_removename`, `_replace` are the public node-format entry points.
- Dependencies: relies on DA btree navigation (`xfs_da3_*`), data-block free-space mutation from `xfs_dir2_data.c`, leaf helper routines from `xfs_dir2_leaf.c`, and inode extent growth/shrink helpers.
- Integration role: this is the scalable directory format once single-block layouts overflow; free blocks track per-data-block largest freespace, leafn blocks index names by hash, and DA code handles upper tree levels.
- Risks: `state->extrablk` ownership is subtle because it sometimes carries a free block and sometimes a data block; free-table `nvalid`/`nused` and `NULLDATAOFF` semantics must stay aligned with data-block reality; split/rebalance code assumes sorted hashes and valid sibling ordering.
- Study notes: inspect `xfs_dir2_node_addname_int` together with `xfs_dir2_node_find_freeblk` to understand how node directories choose space, and compare `xfs_dir2_leafn_remove` with leaf-format removal to see where free-block maintenance diverges.

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_priv.h`
- Purpose: private internal interface for dir2/dir3 directory code, exposing shared in-core header abstractions, prototypes, and size/hash helpers used across block/data/leaf/node/shortform implementations.
- Important symbols/configuration: `struct xfs_dir3_icleaf_hdr` and `struct xfs_dir3_icfree_hdr` abstract v2/v3 on-disk layout differences; inline helpers `xfs_dir2_data_unusedsize` and `xfs_dir2_data_entsize` centralize alignment and optional ftype sizing; declarations cover all format transitions and lookup/add/remove/replace paths.
- Dependencies: depends on many filesystem types defined elsewhere (`xfs_mount`, `xfs_da_args`, `xfs_buf`, directory structs) and on feature queries like `xfs_has_ftype`.
- Integration role: this header is the contract that lets the directory-format-specific C files call each other without exposing these internals publicly.
- Risks: `xfs_dir2_data_entsize` is layout-critical for every verifier and offset/tag computation; any mismatch between declared in-core abstractions and on-disk layout rules would break all format handlers.
- Study notes: this file is a good map of the directory subsystem; start here to identify which translation, verification, conversion, and logging helpers belong to each format.

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_sf.c`
- Purpose: implements shortform (in-inode, local-format) directories: entry sizing, inode/filetype encoding, create/lookup/add/remove/replace, conversion to/from block form, and verification.
- Important symbols/configuration: `xfs_dir2_sf_entsize`, `xfs_dir2_sf_nextentry`, `xfs_dir2_sf_get_ino` / `_put_ino`, `xfs_dir2_sf_get_ftype` / `_put_ftype` encode the variable layout; `xfs_dir2_block_sfsize` and `xfs_dir2_block_to_sf` convert block directories back inline; `xfs_dir2_sf_addname` chooses between easy append, hard hole insertion, or block conversion; `xfs_dir2_sf_toino4` / `_toino8` rewrite the whole fork when inode width changes.
- Dependencies: coupled to inode local-data helpers (`xfs_idata_realloc`, `xfs_init_local_fork`), directory geometry, and block-format helpers for conversion. Ftype support is conditional on `xfs_has_ftype`.
- Integration role: this is the smallest directory representation and the shrink target for block directories and some exchange-map postprocessing.
- Risks: shortform layout is densely packed and mutable-width (`i8count` controls 4-byte vs 8-byte inode storage); add/remove/replace paths can trigger full buffer rewrites and size/offset recalculation; conversion decisions depend on block-form fit estimates, not just inline byte count.
- Study notes: the key invariants are monotonic offsets, correct `i8count`, and exact `i_disk_size`; `xfs_dir2_sf_verify` mirrors those invariants and is useful as the mental model.

## `sources/bpf-next/fs/xfs/libxfs/xfs_dquot_buf.c`
- Purpose: verifies, repairs, and timestamps on-disk quota blocks (`xfs_dqblk` / `xfs_disk_dquot`), and provides buffer ops for normal IO and readahead.
- Important symbols/configuration: `xfs_dquot_verify` validates quota record type, version, feature bits, limits/timers, and optional expected id; `xfs_dqblk_verify` adds UUID checking; `xfs_dqblk_repair` reinitializes a damaged record; `xfs_dquot_buf_verify_crc` and `xfs_dquot_buf_verify` iterate all dquots in a buffer; `xfs_dquot_buf_ops` and `_ra_ops` install verifier behavior; `xfs_dquot_from_disk_ts` / `_to_disk_ts` translate bigtime-aware timers.
- Dependencies: quota feature bits (`xfs_has_bigtime`), CRC support, mount quotainfo for `qi_dqperchunk`, metadata-directory helpers (`xfs_metadir_*`) for quota inode load/create/link, and health marking.
- Integration role: buffer verification protects quota-file IO; `xfs_dqinode_load` and metadir helpers bridge quota runtime with the on-disk quota inodes.
- Risks: verification intentionally tolerates some uninitialized blocks after crash/quotaoff scenarios, so callers must distinguish “empty but acceptable” from real corruption; bigtime flag/type/id combinations are easy to mishandle.
- Study notes: separate “record validation” (`xfs_dquot_verify`) from “buffer validation” (looping over monotonically increasing IDs). The quota-inode helpers at the bottom are a second concern layered on top of raw buffer verification.

## `sources/bpf-next/fs/xfs/libxfs/xfs_errortag.h`
- Purpose: central registry of XFS error-injection tags and default trigger rates, designed for dual use as plain constants or as an X-macro table.
- Important symbols/configuration: `XFS_ERRTAG_*` defines consecutive numeric ids through `XFS_ERRTAG_MAX`; `XFS_RANDOM_DEFAULT` gives the default probability denominator; when `XFS_ERRTAG` is defined, `XFS_ERRTAGS` expands each tag into `(enum name, sysfs knob, default rate)` triplets.
- Dependencies: consumed by runtime error-injection code and `XFS_TEST_ERROR` users; this subset directly matters because `xfs_exchmaps.c` checks `XFS_ERRTAG_EXCHMAPS_FINISH_ONE`.
- Integration role: provides the stable namespace linking internal failure sites to debug/sysfs controls and test harnesses.
- Risks: numbering must remain consecutive because array sizing depends on `MAX`; comments note `DROP_WRITES` is retained only for rejecting stale user input, which is a compatibility edge case.
- Study notes: useful for tracing fault-injection coverage. The presence of directory and exchmaps-specific tags (`DA_LEAF_SPLIT`, `EXCHMAPS_FINISH_ONE`) shows where developers expect recovery-path testing.

## `sources/bpf-next/fs/xfs/libxfs/xfs_exchmaps.c`
- Purpose: implements deferred exchange of file or attr-fork mappings between two inodes, including estimation, per-step extent swaps, quota/rmap/bmbt reservation modeling, reflink/extent-count flag management, and post-op conversion back to shortform where possible.
- Important symbols/configuration: `struct xfs_exchmaps_adjacent` supports estimation by simulating neighboring mappings; `xfs_exchmaps_check_forks` rejects local-format forks; `xfs_exchmaps_find_mappings` walks both forks, optionally skipping unwritten/hole regions from inode1 when `XFS_EXCHMAPS_INO1_WRITTEN` is set; `xfs_exchmaps_one_step` does the unmap/remap swap; `xfs_exchmaps_finish_one` drives deferred progress and post-op cleanup; `xfs_exchmaps_estimate` / `_estimate_overhead` bound exchange count, extent-count growth, and reservation needs; `xfs_exchange_mappings` queues the intent.
- Dependencies: deep integration with bmap, defer ops, transaction/quota logging, reflink/COW state, attr leaf helpers, directory block-to-shortform conversion, remote symlink truncation/read, and errortag injection via `XFS_ERRTAG_EXCHMAPS_FINISH_ONE`.
- Integration role: general-purpose infrastructure for block-range exchange, but this file explicitly knows how to restore higher-level inode fork encodings after raw mapping swaps, including attrs, directories, and symlinks.
- Risks: the code assumes both forks are flushed and exclusively ILOCKed so bmapi reads never return delalloc; estimation of extent-count delta is conservative but complex; attr/dir/symlink shortform restoration is format-specific and can fail after the mapping work has completed, which is why the intent tracks post-op flags.
- Study notes: separate the workflow into four phases: request validation, reservation estimation, deferred mapping exchange, and post-op normalization. The directory/symlink conversion helpers near the middle are the bridge from low-level extent swapping back to inode-format semantics.

## `sources/bpf-next/fs/xfs/libxfs/xfs_exchmaps.h`
- Purpose: public internal header for mapping-exchange operations, defining in-core intent state, request parameters, flag partitions, and function entry points.
- Important symbols/configuration: `struct xfs_exchmaps_intent` carries resumable deferred state; `__XFS_EXCHMAPS_INO2_SHORTFORM` is an internal-only cleanup flag; `XFS_EXCHMAPS_PARAMS` defines user-supplied flag mask; `struct xfs_exchmaps_req` contains caller inputs plus estimator outputs (`ip*_bcount`, `ip*_rtbcount`, `resblks`, `nr_exchanges`); `xfs_exchmaps_whichfork` and `xfs_exchmaps_reqfork` select data vs attr fork from flags.
- Dependencies: relies on externally defined flag bits such as `XFS_EXCHMAPS_ATTR_FORK`, `XFS_EXCHMAPS_SET_SIZES`, and `XFS_EXCHMAPS_INO1_WRITTEN`; tied to transaction/inode types and the intent cache lifecycle.
- Integration role: this is the API boundary between callers that want to exchange mappings and the implementation in `xfs_exchmaps.c`.
- Risks: flag layering matters: callers must only pass logged/public flags, while implementation may add internal flags in the high bit; estimator output fields must be zero-initialized by callers before use.
- Study notes: read this header before the `.c` file to understand which fields are caller contract versus internal continuation state.
