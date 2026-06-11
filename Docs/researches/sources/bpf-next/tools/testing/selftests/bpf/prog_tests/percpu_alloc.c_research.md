# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/percpu_alloc.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/percpu_alloc.c`
- Purpose: broad suite for percpu allocation semantics across arrays and cgroup local storage, failure cases, and new `BPF_F_CPU`/`BPF_F_ALL_CPUS` map-operation flags.
- Important symbols/config: `test_array()`/`test_array_sleepable()` and `test_cgrp_local_storage()` run programs that verify percpu field aggregation; `test_failure()` dispatches verifier failures; `test_percpu_map_op_cpu_flag()` exhaustively checks update/lookup/batch semantics for specified CPU versus all CPUs, expected `-ERANGE`/invalid-flag errors, and per-CPU data layout; non-percpu maps are checked to reject CPU flags.
- Dependencies/integration: uses three skeletons, cgroup helpers, batch map APIs, and dynamic map-type selection for percpu array/hash/LRU hash and cgroup storage.
- Risks/study notes: dense API-surface test with both runtime semantics and input-validation coverage; likely the best visible reference here for userspace semantics of `BPF_F_CPU` and `BPF_F_ALL_CPUS`.
