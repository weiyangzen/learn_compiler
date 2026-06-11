# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/preempt_lock.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/preempt_lock.c`
Purpose: verifier coverage for `bpf_preempt_disable()/enable()` balancing and forbidden sleepable operations in non-preemptible regions. It mixes failing entry programs, helper subprograms, global subprogram call chains, and successful balanced cases including `bpf_guard_preempt()`. Dependencies are `bpf_experimental.h`, weak ksym `bpf_copy_from_user_str`, and verifier message matching; risk is the file is about control-flow/resource-state validation, not runtime behavior.
