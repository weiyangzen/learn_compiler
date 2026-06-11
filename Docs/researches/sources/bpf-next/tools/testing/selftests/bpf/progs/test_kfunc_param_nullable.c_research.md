# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_kfunc_param_nullable.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_kfunc_param_nullable.c`
This checks nullable kfunc dynptr parameters. `kfunc_dynptr_nullable_test1/2` pass valid combinations, while `test3` deliberately passes `NULL` for a trusted first dynptr and expects verifier rejection. It integrates with test module kfunc definitions from `bpf_testmod_kfunc.h`.
