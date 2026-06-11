# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_iter_memcg.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_iter_memcg.c`
Purpose: tests a cgroup iterator that queries memcg statistics for the current cgroup.

Important symbols/configuration: `read_stats()` drives the iterator but expects no textual output; results are read from `skel->data_query->memcg_query`. `test_anon()`, `test_file()`, `test_shmem()`, and `test_pgfault()` each create a specific kind of memory activity and then assert the corresponding counters (`nr_anon_mapped`, `nr_file_pages`, `nr_file_mapped`, `nr_shmem`, `pgfault`) increased.

Dependencies/integration: depends on `cgroup_iter_memcg.skel.h`, memcg-aware kernel stats, cgroup helpers, and file/memfd/mmap syscalls.

Risks: counter changes are asserted only as `> 0`, which is robust but still assumes the activity is charged to the joined cgroup. File-backed behavior may vary with kernel/accounting configuration.

Study notes: the design pattern here is iterator-as-query, with results exposed through a custom data section instead of iterator output.
