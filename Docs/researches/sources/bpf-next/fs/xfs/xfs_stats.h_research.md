# Research: sources/bpf-next/fs/xfs/xfs_stats.h

Source group: `group-003707-8ba63c9571e9`
Grouped report: `Docs/researches/groups/group-003707-8ba63c9571e9_research.md`

## `sources/bpf-next/fs/xfs/xfs_stats.h`
- Purpose: defines the on-CPU XFS statistics layout, btree-stat index conventions, and fast macros for updating both global and per-mount counters.
- Important symbols: `enum` `__XBTS_*` defines fixed per-btree counter offsets; `struct __xfsstats` is the canonical stats layout; `xfsstats_offset(f)` and `XFS_STATS_CALC_INDEX(member)` convert struct offsets to 32-bit index space; `struct xfsstats` overlays struct and array access.
- Dependencies: uses `linux/percpu.h`; assumes an external `struct xstats xfsstats` and per-mount `mp->m_stats.xs_stats` fields exist elsewhere.
- Integration role: this header is the ABI contract for all stats producers and for text/sysfs/proc formatting code. The `XFS_STATS_*` macros are the write-side API used throughout XFS.
- Risks: the array view is only sized through `xfsstats_offset(xs_qm_dquot)`, so later 64-bit fields are intentionally excluded from generic 32-bit indexed updates. Any struct layout change can silently break index-based consumers. `XFS_STATS_DEC_OFF` appears to be a no-op macro body instead of decrementing, which is a strong review point.
- Study notes: the layout intentionally appends new btree stat families in emission order to preserve stable offsets; the split between 32-bit indexed counters and trailing 64-bit precision counters is central to understanding formatting code.
