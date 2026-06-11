# Research: sources/bpf-next/fs/nfs/sysctl.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs/sysctl.c`
- Purpose: Registers the small `/proc/sys/fs/nfs` sysctl surface for client tuning.
- Important symbols/configuration: `nfs_cb_sysctls[]` exposes `nfs_mountpoint_timeout` via `proc_dointvec_jiffies` and `nfs_congestion_kb` via `proc_dointvec`; `nfs_register_sysctl` and `nfs_unregister_sysctl` manage the table lifetime.
- Dependencies/integration: Called from NFS filesystem registration in `super.c`; the exported variables themselves live elsewhere in client code.
- Risks/study notes: Only registration is here; semantics of the tunables come from other files. `nfs_congestion_kb` directly affects writeback throttling logic in `write.c`.
