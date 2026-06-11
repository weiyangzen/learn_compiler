# Research: sources/bcc/libbpf-tools/mdflush.h

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/mdflush.h`
- **Purpose:** Shared event ABI between the BPF program and userspace printer for `mdflush`.
- **Important symbols/configuration:** Defines `TASK_COMM_LEN`, `DISK_NAME_LEN`, and `struct event { __u32 pid; char comm[16]; char disk[32]; }`.
- **Dependencies/integration/risks:** This file is the contract both sides must compile against. Small fixed-width string buffers keep event size simple, but truncation of long disk names or command names is expected.
