# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/get_func_args_test.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/get_func_args_test.c`
Purpose: checks helper/kfunc support for reading function arguments from fentry/fexit/fmod_ret and session-style hooks. Important symbols are the two skeletons, the explicit test-run of `test1` and `fmod_ret_test`, and BSS result flags `test1_result` through `test6_result`. Dependencies: kernel test symbols invoked by the BPF programs and `trigger_module_test_read(1)`. Risks/study notes: return-value assertions for `fmod_ret_test` encode both a high-half flag and a low-half adjusted return, so it doubles as behavioral ABI documentation.
