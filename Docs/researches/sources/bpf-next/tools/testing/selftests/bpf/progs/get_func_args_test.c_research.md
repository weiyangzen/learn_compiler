# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/get_func_args_test.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/get_func_args_test.c`
Purpose: baseline helper tests for function arg/ret introspection across fentry, fexit, fmod_ret, and tp_btf. Important symbols are `test1_result`..`test6_result` and the corresponding tracing programs using `bpf_get_func_arg_cnt()`, `bpf_get_func_arg()`, and `bpf_get_func_ret()`; study notes should emphasize 32-bit argument upper-half caveats and changed return value propagation through `fmod_ret`.
