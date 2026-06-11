# Research: sources/bpf-next/fs/gfs2/trace_gfs2.h

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/trace_gfs2.h`
- Purpose: tracepoint definitions for GFS2 locking, journal/log activity, block mapping/allocation, and reservation behavior.
- Important symbols/config: printable-state macros (`glock_trace_name`, `block_state_name`, `show_glock_flags`), reservation trace enums `TRACE_RS_*`, and trace events such as `gfs2_glock_state_change`, `gfs2_demote_rq`, `gfs2_log_flush`, `gfs2_bmap`, `gfs2_iomap_*`, `gfs2_block_alloc`, and `gfs2_rs`.
- Dependencies/integration/risk/study notes: included by operational hot paths like `rgrp.c` and `trans.c`; event field layouts are effectively tooling-facing ABI for tracing scripts, so changes here have observability impact even though they are not normal kernel UAPI.
