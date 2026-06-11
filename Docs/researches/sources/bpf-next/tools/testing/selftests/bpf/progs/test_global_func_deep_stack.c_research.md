# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func_deep_stack.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func_deep_stack.c`
Macro-generated deep call-chain selftest that measures stack limit behavior with many noinline functions. `global_func_deep_stack_success()` calls `f31()` and should pass, while `global_func_deep_stack_fail()` calls `f32()` and should exceed the 512-byte effective stack budget. It integrates as a precise boundary test for rounded stack depth across long call chains.
