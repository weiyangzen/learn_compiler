# Research: sources/bcc/libbpf-tools/vfsstat.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/vfsstat.h`
Shared enum for VFS statistic indices. `enum stat_types` defines the slot order used by both BPF increments and user-space column labels. Layout stability matters because the BPF side writes directly into a raw BSS array indexed by these constants.
