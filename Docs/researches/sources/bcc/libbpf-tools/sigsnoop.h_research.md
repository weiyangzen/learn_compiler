# Research: sources/bcc/libbpf-tools/sigsnoop.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/sigsnoop.h`
Shared ABI between kernel and user sides for `sigsnoop`. `struct event` carries sender PID/COMM, target PID/COMM, signal number, and syscall/tracepoint result, so layout stability matters for perf-buffer decoding. Study note: this header is the only schema tying the BPF map value and user-space event printer together.
