# Research: sources/bpf-next/kernel/cgroup/namespace.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/cgroup/namespace.c`
- Purpose: cgroup namespace creation, installation, ownership, and proc-ns plumbing.
- Important symbols/configuration: `inc_cgroup_namespaces()` / `dec_cgroup_namespaces()`, `alloc_cgroup_ns()`, exported `free_cgroup_ns()`, `copy_cgroup_ns()`, `cgroupns_install()`, `cgroupns_get()/put()/owner()`, `cgroupns_operations`.
- Dependencies: namespace core (`ns_common`, `nsproxy`, proc namespace ops), ucount limits, css_set pinning, namespace tree helpers, user-namespace capability checks.
- Integration role: supports `CLONE_NEWCGROUP`, ties each namespace to a snapshot `root_cset` of the creator, and registers procfs namespace operations.
- Risks: `copy_cgroup_ns()` cannot take `cgroup_mutex`, so it snapshots the current `css_set` under `css_set_lock`; lifetime spans `root_cset`, `ucounts`, `user_ns`, and namespace-tree membership; installation requires CAP_SYS_ADMIN in both caller and target namespace owner.
- Study notes: a new cgroup namespace does not clone cgroup state; it records a different view root via `root_cset`.
