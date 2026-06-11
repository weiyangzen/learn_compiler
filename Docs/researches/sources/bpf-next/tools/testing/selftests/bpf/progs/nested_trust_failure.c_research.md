# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/nested_trust_failure.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/nested_trust_failure.c`
Purpose: negative verifier cases for nested trusted/untrusted pointer handling. It defines `sk_storage_map`, then intentionally passes `task->user_cpus_ptr` to `bpf_cpumask_test_cpu()` and `skb->next` to `bpf_sk_storage_get()`, with expected `__failure` messages documenting the verifier boundary. Study note: the file is useful as a catalog of rejected nested-field trust patterns.
