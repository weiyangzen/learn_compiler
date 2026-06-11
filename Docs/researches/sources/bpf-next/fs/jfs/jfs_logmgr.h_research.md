# Research: sources/bpf-next/fs/jfs/jfs_logmgr.h

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_logmgr.h`
- Purpose: on-disk/in-memory journal ABI for JFS, including log superblock/page/record layouts and the runtime `jfs_log`/`lbuf` structures.
- Important symbols/configuration: fixed log page size `LOGPSIZE=4096`, buffer pool size `LOGPAGES=16`, superblock constants `LOGMAGIC`, `LOGVERSION`, `MAX_ACTIVE`; record type bits like `LOG_COMMIT`, `LOG_SYNCPT`, `LOG_REDOPAGE`, `LOG_UPDATEMAP`; log flags `log_INLINELOG`, `log_SYNCBARRIER`, `log_FLUSH`; group-commit state bits `tblkGC_*`.
- Dependencies/integration: includes `jfs_filsys.h` and `jfs_lock.h`; `struct lrd` embeds `pxd_t`-based metadata and must match log replay expectations; `struct logsyncblk` is a common prefix shared with `metapage` and `tblock`, enabling mixed entries on `log->synclist`.
- Risks/study notes: many structures are layout-sensitive and endian-encoded, so field order and sizes are effectively on-disk ABI; comments note compatibility constraints around split writes and replay; study `struct lrd` together with `xtLog/dtLog/diLog/mapLog` to understand which record variants carry after-images versus allocation-map intent.
