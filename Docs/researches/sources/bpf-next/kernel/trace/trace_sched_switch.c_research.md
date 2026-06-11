# Research: sources/bpf-next/kernel/trace/trace_sched_switch.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_sched_switch.c`
Purpose: captures task command lines and TGIDs around scheduler events, maintains lookup maps, and exposes saved mappings through tracefs.

Important symbols/configuration: reference-counted registration via `sched_cmdline_ref`, `sched_tgid_ref`, `tracing_start_*_record()` and `tracing_stop_*_record()`; `probe_sched_switch()` and `probe_sched_wakeup()` feed `tracing_record_taskinfo_sched_switch()`; `saved_cmdlines_buffer` stores a ring of command names keyed through pid maps; `tgid_map` / `tgid_map_max` map pid to last-seen tgid.

Dependencies/integration: subscribes to `sched_wakeup`, `sched_wakeup_new`, and `sched_switch` tracepoints; exports helpers used by other tracers (`tracing_record_cmdline`, `trace_find_cmdline`, `trace_find_tgid`). Exposes seq_file readers through `tracing_saved_tgids_fops`, `tracing_saved_cmdlines_fops`, and a writable size control.

Risks: cmdline storage is deliberately lossy and pid-hash based (`PID_MAX_DEFAULT` mask), so collisions produce `<...>`. Locking requirements are strict: command-line capture expects preemption disabled and uses `arch_spin_trylock()` to avoid scheduler-path stalls, meaning updates may be skipped and retried later through per-CPU `trace_taskinfo_save`.

Study notes: there are two separate caches with different concurrency models. The tgid map uses acquire/release publication; the cmdline map is a bounded overwrite ring.
