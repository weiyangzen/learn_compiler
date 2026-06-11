## `sources/bpf-next/fs/ext4/fast_commit.c`
- Purpose: implements ext4 fast commit tracking, on-disk TLV log emission, commit orchestration, cleanup, and replay. It is the core of the “delta journal” path used instead of full JBD2 commits when operations stay within supported cases.
- Important symbols/configuration: `ext4_fc_disabled`, `ext4_fc_eligible`, `ext4_fc_mark_ineligible`, `ext4_fc_track_*`, `ext4_fc_commit`, `ext4_fc_cleanup`, `ext4_fc_replay`; mount/feature gates include `JOURNAL_FAST_COMMIT`, `EXT4_MF_FC_INELIGIBLE`, and `EXT4_FC_REPLAY`. Per-inode state bits `EXT4_STATE_FC_FLUSHING_DATA` and `EXT4_STATE_FC_COMMITTING` are central to concurrency control.
- Dependencies: tightly coupled to JBD2 fast-commit helpers (`jbd2_fc_*`, `jbd2_complete_transaction`, journal update locking), inode/block mapping (`ext4_map_blocks`, extents helpers), allocation state (`mballoc`), and tracepoints. It also depends on the wire-format definitions from `fast_commit.h`.
- Integration role: tracks directory entry deltas, inode metadata, and data-range changes during normal mutating operations; `fsync` later drives `ext4_fc_commit`. Recovery uses scan + replay passes to validate CRC/tails, record excluded regions, and reconstruct inodes, dirents, and extents.
- Risks: correctness depends on subtle lock ordering (`s_fc_lock` before `i_fc_lock`), wakeup/barrier pairing, and replay idempotence. Unsupported operations mark the fs ineligible, but missed ineligibility cases would be dangerous. Replay directly mutates on-disk metadata and block bitmaps, so malformed TLVs, bad lengths, or mapping changes are high-risk paths.
- Study notes: the file’s opening comment is the best map of semantics. The critical flow is `ext4_fc_track_template` -> queueing -> `ext4_fc_perform_commit` -> `ext4_fc_cleanup`, with replay split between `ext4_fc_replay_scan` and `ext4_fc_replay`.

## `sources/bpf-next/fs/ext4/fast_commit.h`
- Purpose: defines the on-disk fast-commit ABI and the in-kernel replay/tracking state used by `fast_commit.c`.
- Important symbols/configuration: TLV tag constants `EXT4_FC_TAG_*`, `EXT4_FC_SUPPORTED_FEATURES`, wire structs `ext4_fc_tl`, `ext4_fc_head`, `ext4_fc_add_range`, `ext4_fc_del_range`, `ext4_fc_dentry_info`, `ext4_fc_inode`, `ext4_fc_tail`, plus status and ineligibility enums.
- Dependencies: shared format contract with `e2fsprogs/lib/ext2fs/fast_commit.h`; the header explicitly requires byte-identical copies. Kernel-only parts depend on VFS namesnapshots, list heads, and ext4 block types.
- Integration role: this is the format boundary between commit-time encoding and replay-time decoding. The enums also feed stats/reporting (`fc_ineligible_reason_count`) and trace/debug helpers like `tag2str`.
- Risks: any layout drift from userspace tooling or between kernel copies would break replay/inspection. Flexible-array payload structs mean callers must validate lengths precisely before interpreting data.
- Study notes: treat this header as the fast-commit ABI reference. `tag2str` is also a quick guide to semantic categories, though the displayed names are somewhat user-facing rather than exact constant names.

## `sources/bpf-next/fs/ext4/file.c`
- Purpose: implements ext4 regular-file operations for read, write, mmap, open/release, llseek, and splice, with special handling for DIO, DAX, and atomic writes.
- Important symbols/configuration: `ext4_should_use_dio`, `ext4_dio_read_iter`, `ext4_dio_write_iter`, `ext4_buffered_write_iter`, `ext4_dax_*`, `ext4_file_open`, `ext4_llseek`; compile-time DAX paths are guarded by `CONFIG_FS_DAX`. Atomic write handling checks `IOCB_ATOMIC` against `s_awu_min` / `s_awu_max`.
- Dependencies: VFS/iomap/dax APIs, journaling (`ext4_journal_start`, orphan add/del), unwritten extent conversion, quota, fscrypt, fsverity, and ext4 iomap ops. It also depends on ext4 inode state such as inline-data eligibility and `i_disksize`.
- Integration role: this is the main bridge from generic VFS file operations into ext4-specific allocation, journaling, orphan-list safety, and DAX/DIO semantics. `ext4_file_operations` and `ext4_file_inode_operations` expose these hooks to the rest of the filesystem.
- Risks: lock-mode switching in `ext4_dio_write_checks` is subtle; correctness depends on distinguishing overwrite vs extending I/O and aligned vs unaligned writes. DIO fallback into buffered I/O must preserve direct-I/O semantics by flushing/invalidation. Orphan-list handling around extending writes is another failure-sensitive area.
- Study notes: the write path is layered: generic checks -> choose buffered/DIO/DAX -> maybe orphan add -> I/O -> unwritten extent conversion -> inode-size/orphan cleanup. The comments around shared vs exclusive inode locking are especially important.

## `sources/bpf-next/fs/ext4/fsmap.c`
- Purpose: implements ext4’s `getfsmap` support, translating free space and fixed metadata ownership into fsmap records for userspace queries.
- Important symbols/configuration: `ext4_getfsmap`, `ext4_getfsmap_helper`, `ext4_getfsmap_datadev`, `ext4_getfsmap_logdev`, `ext4_getfsmap_find_fixed_metadata`; it uses synthetic owners like `EXT4_FMR_OWN_FREE`, `EXT4_FMR_OWN_LOG`, `EXT4_FMR_OWN_INODES`.
- Dependencies: `fsmap.h` internal types, `linux/fsmap.h` userspace ABI, mballoc range queries (`ext4_mballoc_query_range`), group descriptor helpers, external journal device handling, list sorting, and tracepoints.
- Integration role: assembles a unified block-ownership view by merging three sources: fixed metadata extents, free extents from buddy bitmaps, and the external log device if present. It also synthesizes “unknown owner” gaps when there are unmapped ranges between known records.
- Risks: correctness depends on key ordering, device ordering, and careful gap accounting via `gfi_next_fsblk`. The code allocates and mutates linked lists of metadata extents during queries, so early exits must free state cleanly. Count-only mode and real formatting mode share logic, which raises off-by-one risk.
- Study notes: `ext4_getfsmap_helper` is the central formatter/gap detector. The metadata path is not a reverse-map btree; it is reconstructed from known fixed locations plus free-space scans.

## `sources/bpf-next/fs/ext4/fsmap.h`
- Purpose: declares ext4’s internal fsmap representation and the public ext4-side entry points used by `fsmap.c`.
- Important symbols/configuration: `struct ext4_fsmap`, `struct ext4_fsmap_head`, formatter callback typedef `ext4_fsmap_format_t`, query return codes `EXT4_QUERY_RANGE_ABORT/CONTINUE`, and special owner encodings `EXT4_FMR_OWN_*`.
- Dependencies: depends on generic `struct fsmap` and the `FMR_OWNER` / `FMR_OWN_*` namespace from the generic fsmap ABI.
- Integration role: provides the translation boundary between ext4 block-unit accounting and userspace byte-unit `fsmap` reporting, plus the callback shape used to emit results.
- Risks: owner constants are ABI-facing; changing them would break userspace interpretation. `ext4_fsmap` includes a `list_head`, so it is used both as a record and a list node, which matters when reasoning about lifetime in `fsmap.c`.
- Study notes: `fmr_physical` / `fmr_length` are stored in filesystem blocks internally and converted to bytes only at the userspace boundary.

## `sources/bpf-next/fs/ext4/fsync.c`
- Purpose: implements `ext4_sync_file`, including no-journal fsync, journal-backed fsync, parent-directory syncing for newly created files, and barrier/flush decisions.
- Important symbols/configuration: `ext4_sync_parent`, `ext4_fsync_nojournal`, `ext4_fsync_journal`, `ext4_sync_file`; journaled regular files prefer `ext4_fc_commit`, while non-regular files force full commit via `ext4_force_commit`.
- Dependencies: generic writeback helpers, block flush helpers, ext4 metadata-buffer machinery (`mmb_*`), JBD2 transaction IDs (`i_datasync_tid`, `i_sync_tid`), and the fast-commit implementation.
- Integration role: this is where VFS fsync/fdatasync semantics are turned into ext4 durability actions. It is also the callsite that makes fast commit user-visible for regular files.
- Risks: barrier handling is conditional on whether the journal transaction already implies a data barrier; getting this wrong affects durability ordering. The no-journal path’s recursive parent syncing is unusual but required to avoid losing fresh dentries after crashes.
- Study notes: the journaled path is short because data writeback is delegated to generic helpers and metadata durability is delegated to JBD2/fast commit. The regular-file restriction for fast commit is explicit here.

## `sources/bpf-next/fs/ext4/hash.c`
- Purpose: computes ext4 directory entry hashes for htree indexing, including legacy, half-MD4, TEA, siphash, and Unicode casefolded paths.
- Important symbols/configuration: `TEA_transform`, `half_md4_transform`, `dx_hack_hash_*`, `__ext4fs_dirhash`, `ext4fs_dirhash`; `CONFIG_UNICODE` enables casefolded hashing, and `DX_HASH_*` values select the algorithm.
- Dependencies: ext4 directory hash policy stored elsewhere, fscrypt for siphash on encrypted directories, Unicode normalization/casefold helpers, and ext4 warning/reporting.
- Integration role: used by indexed directories and also by inode allocation heuristics in `ialloc.c` for top-level directory placement. The function supports both plain names and transformed casefolded names.
- Risks: hash algorithm choice is on-disk compatibility-sensitive. Siphash requires an encryption key; without it the function warns and fails. Casefold buffer allocation uses `PATH_MAX`, so callers must tolerate `-ENOMEM` and invalid normalization fallback.
- Study notes: `__ext4fs_dirhash` contains the algorithm core; `ext4fs_dirhash` is mainly a Unicode/casefold wrapper. The code intentionally clears the low bit of the major hash and avoids the EOF sentinel collision.

## `sources/bpf-next/fs/ext4/ialloc.c`
- Purpose: manages inode bitmap validation, inode allocation/freeing, allocator heuristics, orphan loading, inode counting, and lazy inode-table zeroing.
- Important symbols/configuration: `ext4_read_inode_bitmap`, `ext4_validate_inode_bitmap`, `ext4_free_inode`, `__ext4_new_inode`, `find_group_orlov`, `find_group_other`, `ext4_mark_inode_used`, `ext4_init_inode_table`. Replay mode `EXT4_FC_REPLAY` disables some bitmap validation/corruption heuristics.
- Dependencies: quota, fscrypt, ACL/xattr/security initialization, journaling, block/inode bitmap checksum helpers, flex-group stats, ext4 group descriptors, and directory hashing (`ext4fs_dirhash`) for Orlov placement.
- Integration role: central allocation layer for new inodes and cleanup of deleted ones. It ties together policy (Orlov / flex_bg locality), on-disk bitmap updates, quota/security initialization, and recovery-time helpers such as `ext4_mark_inode_used`.
- Risks: many paths mix buffer validation, group locks, journal access, and replay exceptions; corruption handling is a major concern. The allocator opens transactions lazily in some cases, which complicates error paths. Recent-delete avoidance in no-journal mode is heuristic and intentionally not strict.
- Study notes: `__ext4_new_inode` is the main allocation pipeline; read it alongside `find_group_orlov` and `ext4_mark_inode_used`. The replay-aware branches show where fast-commit recovery needs looser normal-time validation.

## `sources/bpf-next/fs/ext4/indirect.c`
- Purpose: implements mapping, allocation, truncation, and hole-punching for non-extent ext4 inodes that still use direct/indirect/double-indirect/triple-indirect block pointers.
- Important symbols/configuration: `ext4_block_to_path`, `ext4_get_branch`, `ext4_ind_map_blocks`, `ext4_alloc_branch`, `ext4_splice_branch`, `ext4_ind_truncate`, `ext4_ind_remove_space`. The code assumes the inode is not extent-based and explicitly rejects bigalloc allocation for this path.
- Dependencies: JBD2 write-access/dirtying, block allocation helpers (`ext4_mb_new_blocks`, `ext4_new_meta_blocks`), truncate helpers, inode/block validity checks, and `i_data_sem` locking.
- Integration role: this is the legacy block-mapping backend used by `ext4_map_blocks()` when the inode does not carry `EXT4_INODE_EXTENTS`. It also supplies truncate and punch-hole logic for that legacy format.
- Risks: the code must maintain tree consistency across partial allocation, transaction restarts, and truncation races. Credit-restarter logic intentionally drops `i_data_sem`, so correctness depends on the surrounding truncation invariants. Any corruption in indirect blocks can cascade into block-freeing mistakes, hence the repeated validity checks.
- Study notes: the central flow is path decode -> branch lookup -> optional allocate/splice. Truncation/removal code is more intricate than mapping code because it must preserve partially shared branches while freeing everything beyond a logical cutoff.
