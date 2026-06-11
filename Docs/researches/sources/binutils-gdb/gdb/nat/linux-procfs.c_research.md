# Research: sources/binutils-gdb/gdb/nat/linux-procfs.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-procfs.c`
- Purpose: Linux `/proc` helpers for thread/process state, names, stat-field parsing, thread enumeration for attach, executable path lookup, and one-time procfs warnings.
- Important symbols/configuration: `linux_proc_get_tgid`, `linux_proc_get_tracerpid_nowarn`, stopped/zombie/gone predicates, `linux_proc_get_stat_field`, `linux_proc_tid_get_name`, `linux_proc_attach_tgid_threads`, `linux_proc_pid_to_exec_file`.
- Dependencies/integration: consumes `/proc/<pid>/status`, `/proc/<pid>/task/*`, `/proc/<pid>/exe`, and `read_text_file_to_string`; attach enumeration uses `(lwp,starttime)` pairs to avoid PID-reuse confusion.
- Risks/study notes: procfs parsing is intentionally defensive around missing files and dead tasks. `linux_proc_get_stat_field` depends on finding the last `)` in `/proc/.../stat` to skip the `comm` field safely.
