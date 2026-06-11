# Research: sources/bcc/libbpf-tools/execsnoop.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/execsnoop.h`
- Purpose/role: shared ABI and sizing macros for exec event capture.
- Key points: `TOTAL_MAX_ARGS`, `ARGSIZE`, `FULL_MAX_ARGS_ARR`, `BASE_EVENT_SIZE`, and `EVENT_SIZE(e)` control how much argv data the BPF side can copy and how much userspace should read; `struct event` carries pid/ppid/uid/retval/arg metadata plus the flattened argv buffer. Study note: this header defines the payload ABI precisely; changing constants impacts verifier pressure, perf payload size, and userspace reconstruction logic.
