# Research: sources/bpf-next/include/linux/sched/xacct.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/xacct.h`
Purpose: tiny extended task accounting helpers for I/O counters. It updates per-task `ioac` fields when `CONFIG_TASK_XACCT` is enabled.
Key symbols: `add_rchar()`, `add_wchar()`, `inc_syscr()`, `inc_syscw()`.
Integration / risks / study notes: disabled builds compile these to no-ops, so callers can instrument unconditionally. The API is intentionally minimal and purely accounting-oriented.
