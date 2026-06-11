# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/read_cgroupfs_xattr.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/read_cgroupfs_xattr.c`
Purpose: read a cgroup xattr while iterating ancestor cgroups from an LSM `file_open` hook. Important symbols are `target_pid`, `xattr_value`, expected string constants, booleans `found_value_a/b`, and `bpf_for_each(css, ..., BPF_CGROUP_ITER_ANCESTORS_UP)` combined with `bpf_cgroup_read_xattr()`. Dependencies are experimental cgroup kfuncs and explicit `bpf_rcu_read_lock`; risk is fixed 64-byte buffer and equality checks assume exact returned lengths.
