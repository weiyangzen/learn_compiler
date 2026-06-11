## `sources/bpf-next/fs/jfs/jfs_logmgr.c`
- Purpose: JFS journal/log manager implementation: appends log records (`lmLog`, `lmWriteRecord`), advances pages (`lmNextPage`), coordinates group commit (`lmGroupCommit`, `lmGCwrite`, `lmPostGC`), manages log lifecycle (`lmLogOpen/Init/Shutdown/Close`), and provides a private log-buffer I/O layer (`lbm*`).
- Important symbols/configuration: global `jfs_external_logs`, `dummy_log`, `log_redrive_list`; per-log serialization via `LOG_LOCK`, `LOGGC_LOCK`, `LOGSYNC_LOCK`; sync heuristics `LOGSYNC_DELTA()` and `LOGSYNC_BARRIER()`; buffer flags `lbmREAD/WRITE/RELEASE/SYNC/FREE/GC/DIRECT`; stats under `CONFIG_JFS_STATISTICS`.
- Dependencies/integration: consumes `struct jfs_log`, `struct lrd`, `struct tblock`, `struct metapage`; updates `mp->lsn`/`tblk->lsn` and `log->synclist`; interacts with transaction manager through `tblkGC_*`, `txLazyUnlock()`, `jfs_flush_journal()`, `jfs_syncpt()`; mount/unmount paths call open/close; block I/O uses `bio`, `submit_bio`, and a dedicated `jfsIOthread` for redrives.
- Risks/study notes: concurrency is the core complexity, especially queue state split across `loglock`, `gclock`, `synclock`, and global cache spinlock; lazy-commit/no-integrity modes bypass normal persistence assumptions; `lbmIODone()` changes queue ownership and may invoke `lmPostGC()` from endio context; worth tracing the lifetime of one COMMIT record from `txCommit()` to `lmWriteRecord()` to `lmPostGC()`/`txLazyUnlock()`.

## `sources/bpf-next/fs/jfs/jfs_logmgr.h`
- Purpose: on-disk/in-memory journal ABI for JFS, including log superblock/page/record layouts and the runtime `jfs_log`/`lbuf` structures.
- Important symbols/configuration: fixed log page size `LOGPSIZE=4096`, buffer pool size `LOGPAGES=16`, superblock constants `LOGMAGIC`, `LOGVERSION`, `MAX_ACTIVE`; record type bits like `LOG_COMMIT`, `LOG_SYNCPT`, `LOG_REDOPAGE`, `LOG_UPDATEMAP`; log flags `log_INLINELOG`, `log_SYNCBARRIER`, `log_FLUSH`; group-commit state bits `tblkGC_*`.
- Dependencies/integration: includes `jfs_filsys.h` and `jfs_lock.h`; `struct lrd` embeds `pxd_t`-based metadata and must match log replay expectations; `struct logsyncblk` is a common prefix shared with `metapage` and `tblock`, enabling mixed entries on `log->synclist`.
- Risks/study notes: many structures are layout-sensitive and endian-encoded, so field order and sizes are effectively on-disk ABI; comments note compatibility constraints around split writes and replay; study `struct lrd` together with `xtLog/dtLog/diLog/mapLog` to understand which record variants carry after-images versus allocation-map intent.

## `sources/bpf-next/fs/jfs/jfs_metapage.c`
- Purpose: metadata page cache layer on top of folios/pages, with JFS-specific objects (`struct metapage`), read/write I/O, journaling interaction, release/invalidate logic, and migration support.
- Important symbols/configuration: metapage locking helpers (`trylock_metapage`, `lock_metapage`, `unlock_metapage`); pooled allocation via `metapage_cache` and `metapage_mempool`; `meta_anchor` for multiple metapages per folio when `MPS_PER_PAGE > 1`; address-space ops `jfs_metapage_aops`.
- Dependencies/integration: maps logical blocks through `xtLookup`; uses `jfs_log` sync list via `remove_from_logsync()` and `mp->lsn/log/clsn`; writeback path respects `mp->nohomeok` and may trigger `jfs_flush_journal()` when metadata cannot go home yet; mount code assigns this aops to metadata inodes.
- Risks/study notes: correctness depends on coordination between folio lock, metapage lock bit, and journal state bits (`META_dirty`, `META_io`, `META_discard`); `release_metapage()` and endio paths both manipulate sync-list membership; migration code must update `mp->data` pointers after folio moves.

## `sources/bpf-next/fs/jfs/jfs_metapage.h`
- Purpose: declares `struct metapage`, its flags, convenience helpers, and external APIs for acquiring/releasing metadata pages.
- Important symbols/configuration: common-prefix fields mirror `struct logsyncblk`; flags `META_locked`, `META_dirty`, `META_sync`, `META_discard`, `META_forcewrite`, `META_io`; access macros `read_metapage()` and `get_metapage()` route to `__get_metapage()`.
- Dependencies/integration: ties metapages directly into log-sync machinery via `lsn`, `clsn`, `log`, `synclist`; helpers like `metapage_nohomeok()`/`metapage_homeok()` are transaction-facing and used by `txLock`/`txUnlock`.
- Risks/study notes: `hold_metapage()`/`put_metapage()` intentionally preserve the folio lock across the pair, so misuse can deadlock; `nohomeok` is both a persistence gate and an extra folio refcount contract; study these helpers before reading transaction code.

## `sources/bpf-next/fs/jfs/jfs_mount.c`
- Purpose: mount-time initialization for JFS aggregates/filesets: validates the superblock, opens special inodes/maps, enables logging, and records mount state.
- Important symbols/configuration: `chkSuper()` enforces JFS signature/version, 4K block size (`PSIZE` only), secondary AIM/AIT sanity, and group-commit flag; `jfs_mount_rw()` reopens maps on remount-rw and calls `lmLogOpen()`, `updateSuper(FM_MOUNT)`, `logMOUNT()`.
- Dependencies/integration: uses `readSuper/updateSuper`, `diReadSpecial/diMount/diUnmount`, `dbMount/dbUnmount`, and `lmLogOpen`; populates `jfs_sb_info` fields like `ipaimap`, `ipbmap`, `ipimap`, `logpxd`, `logdev`, `loguuid`.
- Risks/study notes: mount error unwinding is manual and order-sensitive; `chkSuper()` mutates in-memory superblock flags (`JFS_BAD_SAIT`, `JFS_GROUPCOMMIT`) after validating descriptors; `logMOUNT()` writes an aggregate-level journal record so replay can stop at the right point.

## `sources/bpf-next/fs/jfs/jfs_superblock.h`
- Purpose: defines the on-disk aggregate superblock and exports mount/superblock-related interfaces plus global kernel threads used by JFS.
- Important symbols/configuration: `JFS_MAGIC`, `JFS_VERSION`, `struct jfs_superblock` fields for geometry, flags/state, inline log locations, fsck workspace, UUIDs/labels, and mount-time journal identity (`s_logdev`, `s_logserial`, `s_loguuid`).
- Dependencies/integration: referenced by mount, unmount, and log-init code; `jfsIOthread` and `jfsSyncThread` declared here are consumed by log-buffer redrive and transaction-pressure flushing paths.
- Risks/study notes: this is on-disk ABI, so field sizes/order/endian annotations matter; it also encodes both inline-log and external-log configurations, which downstream code branches on heavily.

## `sources/bpf-next/fs/jfs/jfs_txnmgr.c`
- Purpose: JFS transaction manager: allocates transaction blocks/locks, coordinates transaction begin/commit/abort, formats log records through type-specific helpers, updates allocation maps, and runs background lazy-commit/sync workers.
- Important symbols/configuration: global `TxAnchor` tracks free tids/tlocks, wait queues, anonymous transactions, and lazy unlock queue; tunables `nTxBlock` and `nTxLock`; watermarks `TxLockLWM/HWM/VHWM`; major flows are `txBegin`, `txLock`, `txCommit`, `txRelease`, `txUnlock`, `txUpdateMap`, `jfs_lazycommit`, `jfs_sync`.
- Dependencies/integration: tightly coupled to log manager (`lmLog`, `lmGroupCommit`, `jfs_flush_journal`, `jfs_syncpt`) and metapages (`metapage_nohomeok`, `force_metapage`, `discard_metapage`); record builders `diLog/dtLog/xtLog/mapLog/dataLog` encode `struct lrd` variants defined in `jfs_logmgr.h`; allocation map updates call `dbUpdatePMap`, `dbFree`, `diUpdatePMap`.
- Risks/study notes: lock ordering is subtle because code mixes `TXN_LOCK`, per-inode commit mutexes, metapage locks, and log locks; lazy commit changes object lifetime rules (`tblkGC_LAZY`, extra inode ref for deletes); study the distinction between anonymous tlocks and regular tids, because `txLock()` can transfer ownership from tid 0 into a real transaction.

## `sources/bpf-next/fs/jfs/jfs_txnmgr.h`
- Purpose: defines in-memory transaction, lock, line-lock, xtree-lock, and map-lock structures plus commit/type/state flags.
- Important symbols/configuration: `struct tblock` carries shared logsync prefix, lock chain, log identity, group-commit state, and delete/create payload union; `struct tlock` overlays its `lock[24]` region with `linelock`, `xtlock`, `maplock`, or `xdlistlock`; commit flags `COMMIT_*` and tlock type/flag bits drive most branches in `jfs_txnmgr.c`.
- Dependencies/integration: imports `jfs_logmgr.h`; `tid_to_tblock()` and `lid_to_tlock()` expose global tables; overlay structures are consumed directly by logging code (`lmWriteRecord`) and allocation-map update code.
- Risks/study notes: many comments warn that sizes/alignment must not change, especially because `tid_t`/`lid_t` are 16-bit and the lock overlays assume exact packing; best read alongside `xtLog()` and `txUpdateMap()` to see how each overlay variant is interpreted.

## `sources/bpf-next/fs/jfs/jfs_types.h`
- Purpose: common low-level JFS type definitions and extent helpers used across filesystem, journal, and xattr code.
- Important symbols/configuration: `tid_t`/`lid_t` are `u16`; `struct timestruc_t` is JFS-specific; `pxd_t` packs a 24-bit length plus 40-bit address across `len_addr`/`addr2`; `dxd_t` wraps a data extent with flags like `DXD_INLINE` and `DXD_EXTENT`.
- Dependencies/integration: `pxd_t` helpers (`PXDlength`, `PXDaddress`, `lengthPXD`, `addressPXD`) are used throughout log records, superblocks, mount geometry, and transaction map updates; `component_name` feeds Unicode conversion helpers.
- Risks/study notes: these are binary layout primitives, so masking/shifting/endian conversion is critical; any bug in `pxd_t` packing would corrupt all callers, making this header foundational for on-disk correctness.

## `sources/bpf-next/fs/jfs/jfs_umount.c`
- Purpose: unmount-time teardown for JFS, including final journal flushes, map/inode shutdown, metadata writeback, superblock cleanup, and log closure.
- Important symbols/configuration: `jfs_umount()` handles full unmount; `jfs_umount_rw()` is the read-write shutdown helper; both flush the journal before final sync and call `updateSuper(FM_CLEAN)` before `lmLogClose()`.
- Dependencies/integration: complements `jfs_mount.c`; uses `jfs_flush_journal`, `diUnmount/diFreeSpecial`, `dbUnmount/dbSync`, `filemap_write_and_wait`, and log locking to prevent `write_special_inodes()` from seeing partially torn-down `sbi` fields.
- Risks/study notes: ordering is critical: it flushes journal first, nulls special inode pointers under `LOG_LOCK(log)`, writes metadata home, then marks the superblock clean; the comment around `write_special_inodes` highlights a real race being avoided.

## `sources/bpf-next/fs/jfs/jfs_unicode.c`
- Purpose: JFS filename conversion helpers between on-disk UCS-2-like little-endian names and Linux byte strings.
- Important symbols/configuration: `jfs_strfromUCS_le()` converts to userspace-visible strings using an optional NLS table; `jfs_strtoUCS()` converts from bytes to wide chars; `get_UCSname()` allocates and fills a `component_name`.
- Dependencies/integration: uses `JFS_SBI(...)->nls_tab`; `jfs_unicode.h` provides the wide-char helpers and `component_name` comes from `jfs_types.h`.
- Risks/study notes: without a codepage, conversion falls back to Latin-1-ish behavior and warns up to five times for non-Latin-1 characters; `get_UCSname()` must be paired with `free_UCSname()` to avoid leaks.

## `sources/bpf-next/fs/jfs/jfs_unicode.h`
- Purpose: declares Unicode conversion APIs and provides small inline helpers for copying, comparing, endian conversion, and uppercasing JFS wide strings.
- Important symbols/configuration: `free_UCSname`, `UniStrncpy_le`, `UniStrncmp_le`, `UniStrncpy_to_le`, `UniStrncpy_from_le`, `UniToupper`, `UniStrupr`; pulls uppercase tables from `nls_ucs2_data.h`.
- Dependencies/integration: used by directory/name handling code to bridge VFS byte names with JFS on-disk Unicode fields; relies on `wchar_t` and little-endian `__le16` forms.
- Risks/study notes: this is utility code, but it still encodes on-disk string semantics; `UniToupper` uses table/range lookups rather than locale-aware Linux APIs, so behavior is explicitly JFS/NLS-table driven.

## `sources/bpf-next/fs/jfs/jfs_xattr.h`
- Purpose: defines on-disk extended-attribute list layout and declares xattr/security entry points.
- Important symbols/configuration: `struct jfs_ea` and `struct jfs_ea_list`; size/iteration macros `EA_SIZE`, `NEXT_EA`, `FIRST_EA`, `EALIST_SIZE`, `END_EALIST`; limits `MAXEASIZE`/`MAXEALISTSIZE`.
- Dependencies/integration: xattr setters/getters use `tid_t`, so EA updates participate in transaction/journal logic even though implementation is not shown here; security initialization is conditionally compiled under `CONFIG_JFS_SECURITY`.
- Risks/study notes: layout is variable-length and OS/2-compatibility influenced; callers must validate bounds carefully because iteration is macro-based over raw packed storage.
