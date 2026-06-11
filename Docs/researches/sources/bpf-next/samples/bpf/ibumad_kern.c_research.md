# Research: sources/bpf-next/samples/bpf/ibumad_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/ibumad_kern.c`
Tracepoint BPF collector for InfiniBand UMAD events, counting reads and writes by management class in two array maps. Important pieces are the manually mirrored `ib_umad_rw_args` tracepoint payload, handlers for `ib_umad_read_recv`, `ib_umad_read_send`, and `ib_umad_write`, and the fixed 256-entry class-indexed maps. Dependencies are tracepoint format stability and BPF map helpers. Risk is tight ABI coupling: if the tracepoint payload format changes, the mirrored struct becomes wrong.
