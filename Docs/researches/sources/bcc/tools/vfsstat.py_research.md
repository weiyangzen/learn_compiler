# Research: sources/bcc/tools/vfsstat.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/vfsstat.py`
Purpose: periodic VFS operation rate summary for a fixed set of calls rather than all `vfs_*` symbols. Important symbols/configuration: enum `stat_types`, `BPF_ARRAY(stats)`, shared helper `stats_try_increment`, optional `PID_FILTER` text injection, and dual implementations via `KFUNC_PROBE` or plain kprobes. Dependencies/integration: BCC `support_kfunc`, kprobe attachment fallback, Python-side `ctypes.c_int` array indexing, and interval-driven table clear/read. Risks/study notes: coverage is limited to the enumerated operations (`read/write/fsync/open/create/unlink/mkdir/rmdir`); PID filtering is per-event in BPF, and kfunc support materially changes attachment semantics across kernels.
