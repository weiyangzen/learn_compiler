# Research: sources/bcc/libbpf-tools/fsslower.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/fsslower.bpf.c`
- Purpose/role: generic filesystem slow-operation tracer that reports individual operations exceeding a latency threshold.
- Key points: `starts` stores per-TID `{ts,start,end,fp}` state, `events` emits `struct event`, and both kprobe and fentry/fexit dummy sections share `probe_entry`/`probe_exit`; emitted rows include op type, bytes, offset, basename, and latency. Risks/study notes: attach targets are supplied by userspace, basename only is captured, and `min_lat_ns` filtering happens after exit, so all matched entries still incur start-state tracking overhead.
