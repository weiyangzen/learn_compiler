# Research: sources/bcc/libbpf-tools/gethostlatency.bpf.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/gethostlatency.bpf.c`
Minimal uprobe/uretprobe program pair for libc resolver calls. `probe_entry()` records start time, PID, comm, and user-provided hostname string into the `starts` hash keyed by TID; `probe_return()` turns the saved timestamp into a latency delta and emits the whole `struct event` through a perf buffer before deleting the state entry. It depends on pt_regs calling convention helpers and the shared `event` layout from `gethostlatency.h`. Risks/study notes: only the first function argument is captured and only if non-null; host capture uses `bpf_probe_read_user()` into a fixed 80-byte buffer, so long names truncate; the map is keyed by TID, which matches nested thread activity better than PID.
