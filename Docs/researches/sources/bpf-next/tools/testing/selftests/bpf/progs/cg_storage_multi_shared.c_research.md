# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cg_storage_multi_shared.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cg_storage_multi_shared.c`
Shared-storage variant where the cgroup storage map’s key type is `__u64` instead of `struct bpf_cgroup_storage_key`, otherwise mirroring the isolated case. Role is testing shared attachment behavior under a different map declaration pattern.
