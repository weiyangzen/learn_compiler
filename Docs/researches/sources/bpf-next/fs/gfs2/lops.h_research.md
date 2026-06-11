# Research: sources/bpf-next/fs/gfs2/lops.h

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/lops.h`
- Purpose: Declares log-operation interfaces and provides inline dispatchers over the `gfs2_log_ops[]` table.
- Important symbols/configuration: `buf_limit`, `databuf_limit`; dispatchers `lops_before_commit`, `lops_after_commit`, `lops_before_scan`, `lops_scan_elements`, `lops_after_scan`; low-level log helpers declarations.
- Dependencies: `incore.h`, Linux list types, and the `struct gfs2_log_operations` definition from included GFS2 headers.
- Integration role: Decouples the generic log flush/replay engine from concrete operation families in `lops.c`.
- Risks: `lops_after_scan` gates on `lo_before_scan` instead of `lo_after_scan`, which is unusual and worth verifying because it may suppress `after_scan` for implementations lacking `before_scan`.
- Study notes: The inline dispatcher pattern is central to understanding how metadata, revoke, and jdata records participate uniformly in commit and replay.
