# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/btf__stack_arg_precision.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf__stack_arg_precision.c`
Feature-gated helper fixture for stack-argument kfunc calls: on supported arch/features it defines `subprog_call_mem_kfunc()` with an 8-byte stack buffer passed to `bpf_kfunc_call_stack_arg_mem()`, otherwise a stub. Role is verifier precision around stack-argument size/range tracking.
