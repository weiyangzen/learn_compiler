# Research: sources/bpftrace/src/stdlib/system/system.bpf.c

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/system/system.bpf.c`
Purpose: small BPF stdlib wrappers for miscellaneous system helpers. Important symbols: `__get_numa_node_id`, `__override`, `__probe_write_user`. Dependencies: asm errno/posix types, vendored Linux types, `<bpf/bpf_helpers.h>`. Integration role: exports selected low-level helpers under stdlib naming. Risks/study notes: `bpf_override_return` and `bpf_probe_write_user` are privileged/sensitive helpers and the wrapper adds no safeguards.
