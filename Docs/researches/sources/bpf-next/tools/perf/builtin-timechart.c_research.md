# Research: sources/bpf-next/tools/perf/builtin-timechart.c

Source group: `group-004445-7f929a6dda50`
Grouped report: `Docs/researches/groups/group-004445-7f929a6dda50_research.md`

## `sources/bpf-next/tools/perf/builtin-timechart.c`
- Purpose: implements `perf timechart`, both recording the needed tracepoints and converting trace data into an SVG timeline of CPU activity, power states, wakeups, and optionally IO/syscall activity.
- Important symbols/configuration: `struct timechart` is the command state container; `per_pid`, `per_pidcomm`, `cpu_sample`, `io_sample`, `power_event`, and `wake_event` form the in-memory model; `cmd_timechart()` exposes flags for power-only/tasks-only/IO-only/backtraces/topology/highlighting/min visual IO time/merge distance.
- Trace handling: `process_sample_event()` updates global trace bounds and dispatches to per-tracepoint handlers stored in `evsel->handler`; handlers like `process_sample_sched_switch`, `process_sample_cpu_frequency`, and the `process_enter_*`/`process_exit_*` pairs build linked-list samples for later rendering.
- Rendering pipeline: `end_sample_processing()` closes open power-state intervals, `sort_pids()` orders processes, `determine_display_*()` decides which tasks are visible based on time/bytes or filters, and `write_svg_file()` drives `svghelper` calls through `draw_cpu_usage`, `draw_process_bars`, `draw_io_bars`, `draw_c_p_states`, and `draw_wakeups`.
- Record integration: `timechart__record()` and `timechart__io_record()` construct `perf record` argv arrays programmatically, selecting tracepoints for power/scheduler or IO/poll/network capture and then delegating to `cmd_record()`.
- Dependencies: depends on perf session replay, tracepoint field extraction via `evsel__intval`, symbol/callchain resolution for optional backtraces, SVG output helpers, and perf header env data for CPU count and topology.
- Risks: `MAX_CPUS` fixed-size global arrays have no visible bounds checks against traced CPU ids; the data model uses many heap-allocated linked lists and duplicated strings/backtrace blobs with limited cleanup in this excerpt; `sort_pids()` is O(n²); partial syscall capture is tolerated by dropping malformed start/end pairs, which keeps rendering alive but can skew totals.
- Study notes: the code is easiest to follow as a two-mode tool: record-mode just builds a tracepoint recipe, while report-mode is an event-to-graph transformer. For correctness, focus on state transitions in `sched_switch`/`sched_wakeup` and on how enter/exit syscall pairs become merged IO rectangles.
