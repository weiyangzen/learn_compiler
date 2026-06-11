# Research: sources/bcc/libbpf-tools/syscount.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/syscount.h`
Shared aggregation value for `syscount`. `struct data_t` holds `count`, optional accumulated `total_ns`, and a process `comm`; `MAX_ENTRIES` sizes the backing maps. This is a value-only schema; the key type is chosen on the BPF side (`pid` or syscall ID).
