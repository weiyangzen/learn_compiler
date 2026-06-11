# Research: sources/bpf-next/ipc/ipc_sysctl.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/ipc/ipc_sysctl.c`
- Purpose: registers `/proc/sys/kernel/*` sysctls for SysV IPC and binds them to per-IPC-namespace state.
- Important symbols/config: `ipc_sysctls[]`, `proc_ipc_dointvec_minmax_orphans`, `proc_ipc_auto_msgmni`, `proc_ipc_sem_dointvec`, globals `ipc_mni`, `ipc_mni_shift`, `ipc_min_cycle`, and `early_param("ipcmni_extend", ...)`.
- Dependencies: sysctl framework, `ipc_namespace`, shm orphan cleanup, semaphore limit checking, and namespace-aware ownership/permission hooks.
- Integration role: `setup_ipc_sysctls()` clones the static table, retargets each `data` pointer from `init_ipc_ns` to a specific namespace, then registers it under `"kernel"`.
- Risks: namespace permission logic is custom and security-sensitive; table cloning relies on pointer identity rewrites; sysctl handlers have side effects such as destroying orphaned shm segments.
- Study notes: the pattern here mirrors `mq_sysctl.c`; compare the two to understand how namespace-specific sysctl sets are built.
