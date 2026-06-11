## `sources/bpf-next/fs/ubifs/sb.c`
- Purpose: owns UBIFS superblock lifecycle: create a default on-flash layout for empty volumes, read/validate/authenticate the superblock, optionally fix up free space, and enable the encryption feature flag.
- Key symbols/config: `DEFAULT_*` geometry constants, `get_default_compressor()`, `create_default_filesystem()`, `validate_sb()`, `authenticate_sb_node()`, `ubifs_read_superblock()`, `ubifs_fixup_free_space()`, `ubifs_enable_encryption()`.
- Dependencies/integration: drives early mount state in `struct ubifs_info`; calls LPT creation (`ubifs_create_dflt_lpt()`), raw node I/O (`ubifs_write_node*`, `ubifs_read_node()`), authentication/HMAC helpers, UUID generation, and later feeds geometry fields consumed by master/LPT/journal setup.
- Risks: geometry math is delicate and mixes percentages, caps, alignment, and minimums; format/feature gating is strict (`fmt_version`, `ro_compat_version`, auth/encryption/double-hash flags); auto-resize mutates `sup->leb_cnt` in memory and sets `superblock_need_write`; free-space fixup rewrites or unmaps every LEB with free tail space and is only safe on first RW mount.
- Study notes: default FS creation writes superblock, root inode, root index, dual master copies, and a fake commit-start node so the image looks like a normally committed filesystem; `validate_sb()` mostly validates fields already copied into `c`, not raw `sup`.

## `sources/bpf-next/fs/ubifs/scan.c`
- Purpose: generic LEB scanner that classifies bytes as valid nodes, pad bytes, empty space, or corruption, and builds `ubifs_scan_leb` metadata for replay, GC, and diagnostics.
- Key symbols/config: `scan_padding_bytes()`, `ubifs_scan_a_node()`, `ubifs_start_scan()`, `ubifs_scan()`, `ubifs_add_snod()`, `ubifs_scan_destroy()`, scan result codes like `SCANNED_EMPTY_SPACE`, `SCANNED_A_NODE`, `SCANNED_A_BAD_PAD_NODE`.
- Dependencies/integration: uses `ubifs_leb_read()`, `ubifs_check_node()`, and key extraction helpers; produced scan lists are consumed by journal replay/GC/index-gap logic.
- Risks: padding rules are strict (must be `UBIFS_PADDING_BYTE` and 8-byte aligned); pad nodes are separately validated against LEB bounds; after node scanning, remaining empty space must be all `0xff` and min-I/O aligned or the scan returns `-EUCLEAN`.
- Study notes: `ubifs_start_scan()` intentionally tolerates `-EBADMSG` because node CRCs/hashes provide stronger validation; `sleb->endpt` is aligned up to `min_io_size`, which matters for later write positioning.

## `sources/bpf-next/fs/ubifs/shrinker.c`
- Purpose: implements the global UBIFS VM shrinker that reclaims clean TNC znodes across all mounted UBIFS instances.
- Key symbols/config: global `ubifs_infos` list, `ubifs_infos_lock`, `ubifs_clean_zn_cnt`, `shrinker_run_no`; main workers are `shrink_tnc()`, `shrink_tnc_trees()`, `kick_a_thread()`, `ubifs_shrink_count()`, `ubifs_shrink_scan()`.
- Dependencies/integration: operates on TNC state under `c->umount_mutex` and `c->tnc_mutex`; uses level-order traversal (`ubifs_tnc_levelorder_next()`) and subtree destruction (`ubifs_destroy_tnc_subtree()`); interacts with commit state via `kick_a_thread()` when only dirty znodes exist.
- Risks: correctness depends on lock ordering and skip behavior during unmount or commit contention; `cnext` znodes are intentionally not reclaimed because commit owns them; the global clean-znode counter may transiently go negative, so count reporting clamps to at least 1.
- Study notes: reclaim policy is age-based (`OLD_ZNODE_AGE`, `YOUNG_ZNODE_AGE`) and frees whole clean subtrees for lower traversal overhead; list rotation via `list_move_tail()` provides fairness across mounted volumes.

## `sources/bpf-next/fs/ubifs/super.c`
- Purpose: main UBIFS/VFS integration layer: module init/exit, mount/remount/unmount flow, inode instantiation/validation/writeback, mount option parsing, and early/late constant initialization.
- Key symbols/config: module param `ubifs_default_version`; mount pipeline `mount_ubifs()`; remount helpers `ubifs_remount_rw()`/`ubifs_remount_ro()`; inode paths `ubifs_iget()`, `validate_inode()`, `ubifs_write_inode()`, `ubifs_evict_inode()`; fs-context hooks `ubifs_parse_param()`, `ubifs_get_tree()`, `ubifs_fill_super()`.
- Dependencies/integration: ties together UBI volume opening, superblock/master/LPT/journal/orphan/recovery/auth/sysfs/debug subsystems, background commit thread creation, shrinker registration, compressor init, and VFS `super_operations`.
- Risks: mount error paths are large and order-sensitive; RW mount/remount requires careful sequencing of recovery, dirty-master updates, GC reservation, and buffer/thread allocation; source parsing in `open_ubi()` accepts multiple legacy syntaxes and invalid inputs return `invalf()`.
- Study notes: `init_constants_early()` seeds node-size/range tables before the superblock is read, while `init_constants_sb()` and `init_constants_master()` finish geometry after superblock/master parsing; `mount_ubifs()` is the best map of subsystem bring-up order.

## `sources/bpf-next/fs/ubifs/sysfs.c`
- Purpose: exposes per-mount UBIFS error counters in sysfs and manages the UBIFS kset under `fs_kobj`.
- Key symbols/config: `struct ubifs_attr`, `UBIFS_ATTR*` macros, attributes `errors_magic`, `errors_node`, `errors_crc`, `ubifs_attr_show()`, `ubifs_sysfs_register()`, `ubifs_sysfs_unregister()`, global `ubifs_kset`.
- Dependencies/integration: allocates `c->stats`, publishes a kobject named from `UBIFS_DFS_DIR_NAME` plus `ubi_num/vol_id`, and is called from mount/unmount plus module init/exit.
- Risks: kobject lifetime is explicit and uses `completion` in `ubifs_sb_release()` to wait for teardown; register failure must free both stats and kobject state; attribute values depend on `c->stats` existing for the mount lifetime.
- Study notes: this file is intentionally narrow; it does not update counters, only exposes them.

## `sources/bpf-next/fs/ubifs/tnc.c`
- Purpose: core TNC implementation for lookup, insertion, replacement, deletion, collision handling, leaf-node caching, bulk-read preparation, and replay-safe handling of dangling branches.
- Key symbols/config: old-index RB-tree helpers (`insert_old_idx*`, `destroy_old_idx()`), copy-on-write dirtiness (`dirty_cow_znode()`, `dirty_cow_bottom_up()`), tree search (`ubifs_lookup_level0()`, `lookup_level0_dirty()`), collision resolution (`resolve_collision*`, `fallible_resolve_collision()`), mutation APIs (`ubifs_tnc_add*`, `ubifs_tnc_replace()`, `ubifs_tnc_remove*`, `ubifs_tnc_remove_range()`), read paths (`ubifs_tnc_locate()`, `ubifs_tnc_bulk_read()`).
- Dependencies/integration: central to inode/data/dentry lookups, journal replay, GC relocation, and commit; depends on `tnc_mutex`, znode clean/dirty counters, key comparison helpers, hash verification, write-buffer aware reads, and GC sequencing (`gc_seq`, `gced_lnum`).
- Risks: hashed-key collisions are subtle and can require left/right scans across sibling znodes; replay mode tolerates missing on-media leaves via “fallible” helpers; GC races are handled by dropping the mutex, reading fallibly, then retrying safely if `maybe_leb_gced()` says the LEB may have moved.
- Study notes: leaf-node cache (`zbr->leaf`) only applies to hashed leaves like dent/xent nodes; `old_idx` exists to preserve a recoverable pre-commit index image; the long comment in `ubifs_lookup_level0()` explains why equivalent hashed keys may sit in surprising branches.

## `sources/bpf-next/fs/ubifs/tnc_commit.c`
- Purpose: commit-time TNC machinery that snapshots dirty znodes, assigns on-flash locations, optionally reuses gaps in dirty index LEBs, writes new index nodes, and finalizes znode state.
- Key symbols/config: `get_znodes_to_commit()`, `alloc_idx_lebs()`, `layout_commit()`, `layout_in_gaps()`, `layout_in_empty_space()`, `make_idx_node()`, `write_index()`, `free_obsolete_znodes()`, `ubifs_tnc_start_commit()`, `ubifs_tnc_end_commit()`.
- Dependencies/integration: consumes dirty znodes marked with `COW_ZNODE`, updates `c->zroot` and parent branch hashes, manipulates lprops/index-head state, uses generic LEB scan results for gap filling, and updates budgeting fields like `bi.old_idx_sz`.
- Risks: out-of-space falls back to in-gap commit, which rewrites whole index LEBs atomically and depends on correctly identifying obsolete index nodes; write-time consistency checks verify planned `(lnum, offs, len)` matches actual znode placement; counters are intentionally updated in stages, so transient states are expected during commit.
- Study notes: start/end commit are split phases: `ubifs_tnc_start_commit()` reserves/layouts and freezes dirty znodes into the commit ring via `cnext`, while `ubifs_tnc_end_commit()` writes and then converts surviving znodes back to clean cache entries.

## `sources/bpf-next/fs/ubifs/tnc_misc.c`
- Purpose: shared TNC support code: tree traversals, binary zbranch search, subtree destruction, znode loading from flash, and generic leaf-node reads.
- Key symbols/config: traversal helpers `ubifs_tnc_levelorder_next()`, `ubifs_tnc_postorder_first()`, `ubifs_tnc_postorder_next()`, search helper `ubifs_search_zbranch()`, destruction helpers `ubifs_destroy_tnc_subtree()`/`ubifs_destroy_tnc_tree()`, load/read helpers `read_znode()`, `ubifs_load_znode()`, `ubifs_tnc_read_node()`.
- Dependencies/integration: used by shrinker, lookup/mutation code, and commit/teardown paths; validates on-flash index nodes using node reads plus per-branch hash checks; reads leaf nodes through write-buffer aware I/O when needed.
- Risks: `read_znode()` performs strict structural validation of branch bounds, key types, key ordering, and per-type target lengths, so mount/replay failures can originate here; clean-znode counters are updated on load/destroy and assertions assume those totals stay consistent.
- Study notes: znode allocation uses `kzalloc()` rather than a slab because znode size depends on superblock fanout; traversal helpers explicitly ignore the leaf-node cache and operate only on znode topology.
