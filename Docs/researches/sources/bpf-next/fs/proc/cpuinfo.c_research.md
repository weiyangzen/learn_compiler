# Research: sources/bpf-next/fs/proc/cpuinfo.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/cpuinfo.c`
- Purpose: registers `/proc/cpuinfo`.
- Important symbols: `cpuinfo_open()`, `cpuinfo_proc_ops`, `proc_cpuinfo_init()`, external `cpuinfo_op`.
- Dependencies: architecture/platform-supplied `cpuinfo_op` seq operations and generic proc/seq plumbing.
- Integration role: thin wrapper that attaches the CPU-info producer to the procfs namespace.
- Risks: low in this file; the real ABI/content complexity lives in the externally defined `cpuinfo_op`.
- Study notes: uses `struct proc_ops` instead of `struct file_operations`, and marks the entry permanent through `PROC_ENTRY_PERMANENT`.
