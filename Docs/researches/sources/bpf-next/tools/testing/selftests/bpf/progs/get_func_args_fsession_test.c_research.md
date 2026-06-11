# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/get_func_args_fsession_test.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/get_func_args_fsession_test.c`
Purpose: `fsession` variant of function-argument helper tests, including return-value visibility on both entry and exit phases. Important symbols are `test1_result` and `test1()` using `bpf_get_func_arg_cnt()`, `bpf_get_func_arg()`, `bpf_get_func_ret()`, and `bpf_session_is_return()`; integration is focused on helper semantics under session tracing.
