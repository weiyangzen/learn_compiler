# Research: sources/bcc/libbpf-tools/compat.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/compat.c`
- Purpose/role: userspace wrapper that normalizes polling/consumption over perf buffers and ring buffers.
- Key points: `bpf_buffer__new` probes ringbuf support and mutates map definitions before load (`heap` disabled for ringbuf, `events` rewritten to perf-event array otherwise); `bpf_buffer__open/poll/free` dispatch to libbpf perf/ring APIs. Risks/study notes: this wrapper is only safe when called before BPF object load, and callers must preserve the `events`/`heap` map contract expected by `compat.bpf.h`.
