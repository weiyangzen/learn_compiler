# Research: sources/bpftrace/src/util/cgroup.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/cgroup.cpp`
Provides cgroup ID/path utilities: inode-based path lookup within hierarchies, root discovery from `/proc/mounts`, wildcard-filtered path listing across v1/v2 mounts, and `resolve_cgroupid()` using `name_to_handle_at` or a syscall fallback. It depends on filesystem traversal, wildcard helpers, and `FatalUserException`. Integration role: supports `cgroup_path_t` formatting and user-facing cgroup path resolution. Risks: recursive directory walks can be expensive, cache validity is inode/stat-based only, and the file-handle wrapper relies on layout assertions against libc/kernel headers for ABI correctness.
