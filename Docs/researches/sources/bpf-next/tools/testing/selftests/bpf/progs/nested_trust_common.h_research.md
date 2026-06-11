# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/nested_trust_common.h

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/nested_trust_common.h`
Purpose: shared ksym declarations for nested trusted-pointer tests. It exposes `bpf_cpumask_test_cpu()` and `bpf_cpumask_first_zero()` against `struct cpumask`. Integration role is to centralize prototype shape so success and failure programs exercise the same APIs.
