# Research: sources/bcc/examples/tracing/sync_timing.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/sync_timing.py`
Purpose: measures time between successive `sync` syscalls and prints a message when two syncs occur within one second. It demonstrates temporal state with a single-key hash.

Important symbols/configuration: `BPF_HASH(last)` stores the last timestamp under key `0`; `do_trace()` computes `delta`, prints milliseconds through `bpf_trace_printk`, deletes the old key, then stores the new timestamp. Attachment uses `b.get_syscall_fnname("sync")`.

Dependencies/integration/risk/study notes: this is system-wide, not per-process, so inter-process sync activity is merged into one timeline. The logic intentionally only reports “quick syncs”, dropping longer gaps.
