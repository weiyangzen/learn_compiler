# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ctx.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ctx.c`
Context-detection selftest for task, hardirq, and softirq execution contexts. Important symbols are the global counters, `bpf_in_task()`, `bpf_in_hardirq()`, `bpf_in_serving_softirq()`, and the external kfunc `bpf_kfunc_trigger_ctx_check()`. It integrates with user-space `bpf_prog_test_run` plus `bpf_testmod` hooks to confirm helper context predicates; study the split between the trigger program and observer fentry programs.
