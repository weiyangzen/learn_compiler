# Research: sources/bcc/libbpf-tools/wakeuptime.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/wakeuptime.h`
Shared key schema for wakeup-time aggregation. `struct key_t` contains the waking task name, blocked target name, and kernel stack id; the map value is just a `u64` total blocked time. This header is the ABI link between the BPF aggregation key and the post-run user-space printer.
