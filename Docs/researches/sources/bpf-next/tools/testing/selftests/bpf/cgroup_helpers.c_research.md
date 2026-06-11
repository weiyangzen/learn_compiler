# Research: sources/bpf-next/tools/testing/selftests/bpf/cgroup_helpers.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/cgroup_helpers.c`
- Purpose: substantial userspace support library for creating isolated cgroup test environments, joining/removing cgroups, enabling controllers, manipulating cgroup files/xattrs, and handling both cgroup v2 and `net_cls` cgroup v1 workflows.
- Important symbols: mount/workdir path macros, `setup_cgroup_environment()`, `cleanup_cgroup_environment()`, `enable_controllers()`, `write_cgroup_file*()`, `join_*()`, `create_and_get_cgroup()`, `get_cgroup_id()`, `cgroup_setup_and_join()`, `setup_classid_environment()`, `set_classid()`, `join_classid()`, and `get_cgroup1_hierarchy_id()`.
- Dependencies/integration: depends on `cgroup_helpers.h`, `bpf_util.h`, Linux namespace/mount/cgroup syscalls, `nftw()`, and `/proc/self/cgroup` parsing.
- Risks/study notes: comments mention creating both mount and cgroup namespaces, but the visible code only unshares the mount namespace. Cleanup can fail if processes linger. `get_cgroup1_hierarchy_id()` has a suspicious inner multi-controller comparison using `c` instead of `c3`, which is worth verifying if this path matters.
