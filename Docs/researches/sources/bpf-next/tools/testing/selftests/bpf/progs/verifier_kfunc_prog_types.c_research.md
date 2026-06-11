# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_kfunc_prog_types.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_kfunc_prog_types.c`
Cross-program-type kfunc availability test covering task, cgroup, and cpumask kfunc families. Important symbols are the three helper wrappers `task_kfunc_load_test()`, `cgrp_kfunc_load_test()`, and `cpumask_kfunc_load_test()`, then their `raw_tp`, `syscall`, `tracepoint`, and `perf_event` entrypoints that all must load successfully. Integration role is matrix coverage for kfunc allowlists and refcounted acquire/release APIs; the main risk is program-type gating or reference-lifetime rules changing unevenly across kfunc families.
