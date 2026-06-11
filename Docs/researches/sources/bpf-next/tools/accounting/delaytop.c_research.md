# Research: sources/bpf-next/tools/accounting/delaytop.c

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/tools/accounting/delaytop.c`
- Purpose: interactive/top-like delay accounting monitor that combines taskstats-derived per-task delays with PSI and optional cgroup stats.
- Important symbols/configuration: global `cfg`, `psi`, `tasks`; mode/sort descriptors `field_desc` and `sort_fields`; netlink helpers; PSI readers; interactive UI helpers; `main()` loop.
- Dependencies: generic netlink/taskstats/cgroupstats, `/proc/pressure/*`, `/proc/<pid>/comm`, termios/select for raw-mode UI.
- Integration role: userland consumer of taskstats and PSI APIs; unlike `getdelays`, it periodically scans `/proc`, fetches stats per PID, sorts by average delay, and renders a dashboard.
- Risks: `family_id` is fetched from `TASKSTATS_GENL_NAME` then reused for `CGROUPSTATS_CMD_GET`, which may be incorrect if cgroupstats is not handled by that family. Raw terminal mode is enabled unconditionally and only restored on normal exit path. Frequent stderr warnings during normal polling can make interactive output noisy. PID scan is capped at `MAX_TASKS`.
- Study notes: `mem_delay_total` and `mem_count` are synthetic sums over swapin/reclaim/thrashing/compact/wp-copy; “MEM” is not a kernel-native taskstats field.
