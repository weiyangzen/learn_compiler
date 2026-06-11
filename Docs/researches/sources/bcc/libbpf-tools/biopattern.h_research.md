# Research: sources/bcc/libbpf-tools/biopattern.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biopattern.h`
- Purpose/role: shared per-device counter ABI for the biopattern tool.
- Key points: `struct counter` stores `last_sector`, total `bytes`, and random/sequential counters; `DISK_NAME_LEN` bounds userspace disk-name input. Study note: the BPF map stores mutable in-place counters, so field widths matter for wraparound/atomic update behavior.
