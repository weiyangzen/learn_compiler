# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_storage.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_storage.c`
Contains a normal cgroup-storage counter/drop program and an OOB reproduction path `trigger_oob` that uses a 4-byte cgroup-storage value as input to `bpf_map_update_elem()` on an LRU percpu hash, relying on long-copy rounding. Integration role is both basic storage functionality and a targeted memcpy-size bug reproducer.
