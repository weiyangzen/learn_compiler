# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg_kfunc.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg_kfunc.c`
Purpose: positive kfunc-facing stack-argument coverage. It passes scalars, struct pointers, mixed args, dynptrs, raw memory buffers, iterator objects, const strings, and timers to test kfuncs from `bpf_testmod_kfunc.h`, with feature-gated stubs when unsupported. Dependencies include a custom iterator ksym pair and an array map storing `bpf_timer`.
