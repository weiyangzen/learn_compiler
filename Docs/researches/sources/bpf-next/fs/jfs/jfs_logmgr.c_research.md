# Research: sources/bpf-next/fs/jfs/jfs_logmgr.c

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_logmgr.c`
- Purpose: JFS journal/log manager implementation: appends log records (`lmLog`, `lmWriteRecord`), advances pages (`lmNextPage`), coordinates group commit (`lmGroupCommit`, `lmGCwrite`, `lmPostGC`), manages log lifecycle (`lmLogOpen/Init/Shutdown/Close`), and provides a private log-buffer I/O layer (`lbm*`).
- Important symbols/configuration: global `jfs_external_logs`, `dummy_log`, `log_redrive_list`; per-log serialization via `LOG_LOCK`, `LOGGC_LOCK`, `LOGSYNC_LOCK`; sync heuristics `LOGSYNC_DELTA()` and `LOGSYNC_BARRIER()`; buffer flags `lbmREAD/WRITE/RELEASE/SYNC/FREE/GC/DIRECT`; stats under `CONFIG_JFS_STATISTICS`.
- Dependencies/integration: consumes `struct jfs_log`, `struct lrd`, `struct tblock`, `struct metapage`; updates `mp->lsn`/`tblk->lsn` and `log->synclist`; interacts with transaction manager through `tblkGC_*`, `txLazyUnlock()`, `jfs_flush_journal()`, `jfs_syncpt()`; mount/unmount paths call open/close; block I/O uses `bio`, `submit_bio`, and a dedicated `jfsIOthread` for redrives.
- Risks/study notes: concurrency is the core complexity, especially queue state split across `loglock`, `gclock`, `synclock`, and global cache spinlock; lazy-commit/no-integrity modes bypass normal persistence assumptions; `lbmIODone()` changes queue ownership and may invoke `lmPostGC()` from endio context; worth tracing the lifetime of one COMMIT record from `txCommit()` to `lmWriteRecord()` to `lmPostGC()`/`txLazyUnlock()`.
