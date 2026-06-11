# Research: sources/bcc/libbpf-tools/drsnoop.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/drsnoop.bpf.c`
- Purpose/role: traces direct reclaim begin/end and emits reclaim latency plus reclaimed pages, with optional free-page snapshotting.
- Key points: `start` maps TID to `{ts,nr_free_pages}`, rodata filters are `targ_pid`, `targ_tgid`, and `vm_zone_stat_kaddr`, and both BTF/raw tracepoint versions dispatch into shared handlers. Risks/study notes: extended free-page reporting relies on userspace resolving `vm_zone_stat` and on kernel global layout compatibility.
