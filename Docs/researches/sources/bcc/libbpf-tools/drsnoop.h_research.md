# Research: sources/bcc/libbpf-tools/drsnoop.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/drsnoop.h`
- Purpose/role: event ABI for direct-reclaim notifications.
- Key points: `struct event` carries task, latency, reclaimed-page count, free-page snapshot, and thread PID. Study note: the userspace printer labels `pid` as TID in output, matching the BPF side’s per-thread keying.
