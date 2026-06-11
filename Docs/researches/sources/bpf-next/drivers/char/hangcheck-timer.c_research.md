# Research: sources/bpf-next/drivers/char/hangcheck-timer.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hangcheck-timer.c`
- Purpose: Watchdog-like timer that detects scheduler/timer delays larger than a configured margin and optionally dumps tasks or reboots.
- Important symbols: module params `hangcheck_tick`, `hangcheck_margin`, `hangcheck_reboot`, `hangcheck_dump_tasks`; `hangcheck_fire()` compares `ktime_get_ns()` deltas against `hangcheck_tsc_margin`.
- Dependencies: timer API, reboot API, optional SysRq task dump path, kernel command-line parsing via `__setup` when built-in.
- Integration role: Periodically re-arms a timer and uses high-resolution monotonic time as the “should have fired” reference.
- Risks: Uses wall-clock delay heuristic, not actual I/O fencing; overflow fallback in delta computation is approximate (“or something” comment); false positives possible under extreme suspend/latency conditions.
- Study notes: Defaults are 180s tick and 60s margin in this file, not the older comment example.
