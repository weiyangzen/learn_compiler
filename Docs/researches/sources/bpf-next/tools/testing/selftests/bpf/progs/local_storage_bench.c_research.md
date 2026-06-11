# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/local_storage_bench.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/local_storage_bench.c`
Purpose: benchmark harness comparing task-local-storage lookups to hash-map lookups via arrays of inner maps. Configuration comes from volatile globals (`use_hashmap`, `hashmap_num_keys`, `num_maps`, `interleave`); `get_local()` runs `bpf_loop(10000, ...)` and aggregates `hits` and `important_hits`. Study note: the measured operation is intentionally tiny; external setup determines whether the path is task storage or hash lookup.
