# Research: sources/bpf-next/include/linux/user_namespace.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/user_namespace.h`
Purpose: core data structures and helpers for Linux user namespaces and ucounts/rlimit accounting. Important symbols: `uid_gid_map`, `user_namespace`, `ucounts`, namespace/rlimit enums, map size limits, ref helpers, proc map interfaces, CONFIG_USER_NS fallbacks. Dependencies: namespace core, sched, rcuref, sysctl, workqueue. Integration role: foundational header for UID/GID/projid mappings, per-namespace object limits, and namespace ownership semantics. Risks: `uid_gid_map` uses unioned inline vs heap extent storage, so readers must honor `nr_extents`; fallback `get_user_ns()` returns `&init_user_ns`, which can hide disabled-config semantics; rlimit values are clamped to `LONG_MAX`. Study notes: `USERNS_SETGROUPS_ALLOWED` and `parent_could_setfcap` are policy-critical fields worth tracing in callers.
