# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_stack_arg.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_stack_arg.c`
Purpose: tests new stack-argument calling convention for static subprogs with more than five args, including initialization, branch merging, invalidation, max depth, and slot reuse. Important symbols: feature gate on `__BPF_FEATURE_STACK_ARGUMENT`, subprogs `subprog_6args`, `subprog_7args`, `subprog_deref_arg6`, and failures around `r11` outgoing slots. Dependencies/integration: architecture-limited to x86/arm64 with stack-arg support; mixes normal subprog arithmetic with verifier checks for stale ref/pkt/map-value pointers stored in outgoing arg slots. Risks/study notes: outgoing stack slots are verifier-tracked objects, so releasing a ref or invalidating pkt pointers also invalidates the corresponding stack-arg slot; sequential calls do not implicitly preserve prior writes.
