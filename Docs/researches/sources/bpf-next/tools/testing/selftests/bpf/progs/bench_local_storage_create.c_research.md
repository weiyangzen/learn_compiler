# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bench_local_storage_create.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bench_local_storage_create.c`
Benchmarks task/socket local-storage creation on fork and socket creation paths using `task_storage_map` and `sk_storage_map`, counting successes in `create_cnts` and failures in `create_errs` gated by `bench_pid`. Depends on tracing/net BTF types and local-storage helpers; integration role is measuring `BPF_LOCAL_STORAGE_GET_F_CREATE` cost/behavior, with study focus on benchmark scoping and atomic counter updates.
