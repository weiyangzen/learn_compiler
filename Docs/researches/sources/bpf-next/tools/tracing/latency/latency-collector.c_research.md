# Research: sources/bpf-next/tools/tracing/latency/latency-collector.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/latency/latency-collector.c`
- Purpose: latency tracing daemon that watches `tracing_max_latency` via inotify, optionally configures ftrace, and prints trace snapshots, with multi-threaded/randomized print scheduling to avoid systematic trace loss.
- Important symbols/config: tracer files `TR_MAXLAT/TR_THRESH/TR_CURRENT/TR_OPTIONS`; scheduling policy table; `print_state`, `queue`, `sleep_table`; CLI flags for tracer choice, threshold, scheduler, random sleep, threads, and custom trace files.
- Dependencies/integration: heavy use of `tracefs` for tracer discovery and sysfs file reads/writes; uses `inotify`, pthreads, scheduler APIs, and optionally preconfigured tracing when `--no-ftrace`/custom files are used.
- Risks/study notes: `printstate.cnt_mutex` is never initialized but is locked in `printstate_cnt_*()`; `get_time_in_future()` fails to update `tv_nsec` in the non-overflow case, which can skew timed waits; cleanup/restore logic is careful but complex, so this file is worth studying as a state machine around ftrace ownership and event loss.
