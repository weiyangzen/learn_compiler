# Research: sources/bcc/libbpf-tools/compat.bpf.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/compat.bpf.h`
- Purpose/role: BPF-side compatibility layer that abstracts ring buffer vs perf-event output behind one API.
- Key points: defines a per-CPU `heap` scratch buffer and `events` ringbuf; `reserve_buf()` chooses ringbuf when `struct bpf_ringbuf` exists, else falls back to the heap, and `submit_buf()` either `bpf_ringbuf_submit`s or calls `bpf_perf_event_output`. Risks/study notes: callers must use the paired userspace wrapper and size outputs within `MAX_EVENT_SIZE`, or the perf/ringbuf fallback will diverge.
