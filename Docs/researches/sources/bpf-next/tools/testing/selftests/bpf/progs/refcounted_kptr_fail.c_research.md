# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/refcounted_kptr_fail.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/refcounted_kptr_fail.c`
Purpose: negative cases for refcounted-node ownership leaks and invalid locking across RCU regions. It covers leaked `bpf_refcount_acquire()` results, maybe-null acquire input, owning-ref escape after tree insertion, and a sleepable program that holds a spin lock across distinct RCU critical sections. Integration role is verifier enforcement for refcount/lock state.
