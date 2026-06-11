# Research: sources/bcc/tools/btrfsslower.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/btrfsslower.py`
Purpose: event tracer for slow btrfs reads/writes/opens/fsyncs above a millisecond threshold, with optional CSV and bounded duration.
Important symbols/config: `entryinfo` stores `{ts,offset,file*}` by `pid_tgid`; `trace_return` computes `delta_us`, filters via injected `FILTER_US`, copies filename from `dentry->d_name`, and submits `data_t` with op type.
Dependencies/integration: same kallsyms-based `btrfs_file_operations` filtering as `btrfsdist`; perf buffer in user space decodes op codes `R/W/O/S`.
Risks/study notes: uses `PT_REGS_RC(ctx)` as `size`, which is meaningful for read/write return values but less so for open/fsync; only basename is captured, not full path; frequent cached I/O can make overhead significant.
