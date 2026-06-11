# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg.c`
Purpose: positive coverage for the BPF stack-argument calling convention on supported arches/features. It tests many-arg scalar calls, pointer stack args, mixed scalar/pointer stack args, nested bpf-to-bpf forwarding, dynptr stack args, shared outgoing-arg areas for multiple callees, and async timer callback invocation, with a fallback stub path when unsupported. Dependencies are architecture macros, `__BPF_FEATURE_STACK_ARGUMENT`, timer helpers, and `bpf_dynptr`; study note: the supported and fallback halves are both part of the contract.
