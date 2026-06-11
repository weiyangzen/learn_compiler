# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tracing_struct.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tracing_struct.c`
Purpose: ABI/argument-passing test for tracing functions with struct and union arguments, including by-value structs spanning multiple registers and flexible arrays. Important symbols: local replica structs/unions, many global capture variables (`t1_*`, `t2_*`, `ut1_*`, etc.), and paired `fentry`/`fexit` programs for `bpf_testmod_test_struct_arg_*`. Dependencies/integration: uses `BPF_PROG2`, `bpf_get_func_arg_cnt()`, and `bpf_get_func_arg()` to inspect raw registerized arguments. Risks/study: useful for studying how BPF tracing reconstructs by-value composite arguments across registers and return hooks.
