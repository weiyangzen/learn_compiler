# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/map_kptr_race.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_kptr_race.c`
Purpose: race/UAF regression tests for kptrs after hash-element or storage deletion. It writes ref kptrs into hash/percpu-hash/sk-storage values, deletes the container, then touches the stale pointer again; helper probes on `bpf_map_put`, `htab_map_free`, and `bpf_sk_storage_map_free` let user space detect when the targeted map was actually freed. Risk focus is leaked refs and stale writable access after deletion.
