# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_cpu.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_cpu.c`
- Purpose: cgroup v2 CPU controller suite covering subtree visibility, `cpu.stat`, nice accounting, `cpu.weight`, nested weights, and `cpu.max`.
- Important symbols: `hog_cpus_timed()` is the core workload generator, with process-clock or wall-clock timing modes; `run_cpucg_weight_test()` and `run_cpucg_nested_weight_test()` encode proportional-share experiments; `values_close_report()` is used for tolerant validation.
- Dependencies: cgroup util library, pthreads, `get_nprocs()`, `cpu.stat`/`cpu.max` controller files.
- Integration role: controller-specific behavioral tests layered on generic cgroup process placement helpers.
- Risks: timing-based assertions can be noisy under system load or scheduler interference; several tests skip when CPU count is too low to realize the intended contention model.
- Study notes: the distinction between overprovisioned and underprovisioned scenarios is the key to understanding why equal-weight vs proportional-weight outcomes differ.
