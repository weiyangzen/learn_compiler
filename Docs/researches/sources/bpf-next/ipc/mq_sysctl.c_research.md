# Research: sources/bpf-next/ipc/mq_sysctl.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/ipc/mq_sysctl.c`
- Purpose: registers POSIX mqueue sysctls under `fs/mqueue` and remaps them per IPC namespace.
- Important symbols/config: `mq_sysctls[]`, limit globals for `msg_max` and `msgsize_max`, `setup_mq_sysctls()`, `retire_mq_sysctls()`, and namespace ownership/permission helpers.
- Dependencies: sysctl core, `ipc_namespace`, current creds/groups, and namespace root uid/gid mapping.
- Integration role: complements `mqueue.c` by exposing namespace-local queue count and size limits to sysctl.
- Risks: same cloned-table/pointer-rewrite pattern as SysV sysctls; permission calculation is manual and must stay consistent with namespace ownership semantics.
- Study notes: smaller and simpler than `ipc_sysctl.c`; good entry point for the sysctl registration pattern.
