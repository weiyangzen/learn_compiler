# Research: sources/bcc/libbpf-tools/softirqs.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/softirqs.h`
Minimal shared histogram schema. `MAX_SLOTS` sizes the log2 histogram and `struct hist` is reused by BPF BSS and user-space printers. Study note: this header deliberately contains no softirq enum; that mapping is local to `softirqs.c`.
