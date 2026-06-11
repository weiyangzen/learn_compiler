# Research: sources/bpf-next/fs/gfs2/log.h

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/log.h`
- Purpose: Public log/journal interface and a few small inline helpers for ordered mode and flush reservations.
- Important symbols/configuration: `GFS2_LOG_FLUSH_MIN_BLOCKS`; inline `gfs2_ordered_add_inode`; prototypes for reservation, flush, revoke, AIL, and header-write functions; `gfs2_logd` thread entrypoint.
- Dependencies: `incore.h`, `inode.h`, Linux writeback/list primitives.
- Integration role: Shared contract between transaction, inode, recovery, and metadata code. The inline ordered-mode helper adds inodes to `sd_log_ordered` unless journaled-data mode is active.
- Risks: Header is thin, but misuse of reservation/flush APIs is easy because some functions require `sd_log_flush_lock` held and others explicitly require it not held.
- Study notes: Treat this as the map of major journal subsystems; most substantive behavior lives in `log.c` and `lops.c`.
