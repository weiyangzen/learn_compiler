# Research: sources/bpf-next/fs/proc/proc_sysctl.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/proc_sysctl.c`
- Purpose: full `/proc/sys` implementation: registration, tree management, lookup/readdir, permission checks, read/write dispatch, dentry invalidation, and boot-time `sysctl.*` command-line processing.
- Important symbols/config: registration path (`__register_sysctl_table`, `register_sysctl_sz`, `unregister_sysctl_table`), tree ops (`find_entry`, `insert_header`, `get_subdir`, `sysctl_follow_link`), file ops (`proc_sys_read/write/poll`), and boot helpers (`do_sysctl_args`, `process_sysctl_arg`). `sysctl_lock` serializes tree mutation/use counts.
- Dependencies/integration: tightly coupled to `struct ctl_table_header`, RB-tree directory nodes, procfs inode lifetime hooks, BPF cgroup sysctl hook, and proc temporary mount logic for kernel command line application.
- Risks/study notes: this is one of procfs’ most concurrency-sensitive files. It combines registration reference counts (`count`, `nreg`, `used`), RCU-delayed freeing, dcache invalidation for duplicate names across namespaces, and symlink-like aliasing between sysctl sets.
