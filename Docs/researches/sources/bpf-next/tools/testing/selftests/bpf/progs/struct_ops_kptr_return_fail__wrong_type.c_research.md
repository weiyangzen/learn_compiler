# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_kptr_return_fail__wrong_type.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_kptr_return_fail__wrong_type.c`
Negative type-safety test: it acquires a referenced `struct cgroup *`, casts it to `struct task_struct *`, releases the original task, and returns the wrong-type reference. The verifier message asserts trusted-pointer type preservation on returns.
