# Research: sources/bpftrace/tests/testprogs/mountns_pivot_wrapper.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/mountns_pivot_wrapper.c`
Purpose: launches another test program inside a private mount namespace after `pivot_root`. Important symbols: `mkdir_recursive()`, bind-mount setup, library-directory bind mounts via `glob()`, `SYS_pivot_root`, and final `execv()`. Integration role: tests path resolution through `/proc/PID/root` when the target lives under a pivoted root, closer to container runtimes. Risks: privileged, Linux-specific, and dependent on host library directory conventions.
