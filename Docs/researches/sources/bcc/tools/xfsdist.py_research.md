# Research: sources/bcc/tools/xfsdist.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/xfsdist.py`
Purpose: histogram XFS latency for read/write/open/fsync return paths. Important symbols/configuration: `start` hash by TID, `dist` histogram keyed by `{op, slot}`, generic `trace_entry`, shared `trace_return(op)`, fixed operation labels, and `FILTER_PID` plus `FACTOR` substitutions. Dependencies/integration: BCC kprobe/kretprobe attachment to `xfs_file_*` symbols and interval-based histogram printing via `print_log2_hist`. Risks/study notes: one `start` timestamp per TID means overlapping traced operations on the same thread would collide; the implementation assumes those specific XFS symbol names exist and remain ABI-stable enough for dynamic probes.
