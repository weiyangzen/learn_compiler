# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/nested_trust_success.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/nested_trust_success.c`
Purpose: positive counterparts for nested trust rules. `test_read_cpumask`, `test_skb_field`, and `test_nested_offset` prove that `task->cpus_ptr`, `skb->sk`, and `&task->cpus_mask` are accepted; `sk_storage_map` matches the failure file for symmetry. Integration role is verifier acceptance coverage for nested field trust propagation.
