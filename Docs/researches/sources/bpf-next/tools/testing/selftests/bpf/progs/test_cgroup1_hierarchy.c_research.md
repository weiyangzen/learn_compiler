# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_cgroup1_hierarchy.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_cgroup1_hierarchy.c`
LSM/fentry test for cgroup-v1 ancestry kfuncs. `bpf_link_create_verify()` gates on `BPF_LINK_CREATE`, fetches the current task’s cgroup1 hierarchy via `bpf_task_get_cgroup1()`, optionally looks up an ancestor with `bpf_cgroup_ancestor()`, and rejects if the cgroup ID matches a configured target; the main integration point is policy enforcement over cgroup ancestry.
