# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tid-reuse.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tid-reuse.c`
Purpose: tries to force or statistically encourage thread ID reuse. Important symbols: globals `tid_max`, `thread_counter`, `reuse_time`, `spawner_thread_func`, `linux_proc_get_pid_max`, hooks `after_count` and `after_reuse_time`. Dependencies/role: infinite create/join loop plus optional Linux `/proc/sys/kernel/pid_max` sampling to estimate how long to wait before reuse. Risks/study notes: timing is heuristic and OS-dependent; output line summarizes computed parameters for the harness.
