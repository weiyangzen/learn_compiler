# Research: sources/binutils-gdb/gdb/nat/linux-procfs.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-procfs.h`
- Purpose: declarations and field-index constants for Linux procfs helpers.
- Important symbols/configuration: state/zombie/gone APIs, `LINUX_PROC_STAT_STATE`, `LINUX_PROC_STAT_STARTTIME`, `LINUX_PROC_STAT_PROCESSOR`, `linux_proc_attach_lwp_func`, `linux_proc_pid_to_exec_file`.
- Dependencies/integration: used throughout Linux-native code for attach diagnostics, thread naming, CPU/core lookup, and procfs-derived exec-file resolution.
- Risks/study notes: stat-field indices are hard-coded to procfs(5); wrong numbering would silently break consumers like core lookup and PID-reuse detection.
