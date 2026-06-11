# Research: sources/bpf-next/include/rv/da_monitor.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rv/da_monitor.h`
- Purpose: reusable runtime for deterministic-automata monitors with several storage topologies: global, per-CPU, per-task, and per-object.
- Important symbols: `da_monitor_reset/start`, `da_event()`, `da_handle_event()`, `da_handle_start_event()`, `da_handle_start_run_event()`; storage-specific helpers selected by `RV_MON_TYPE`; hooks `da_monitor_event_hook`, `da_monitor_init_hook`, and `da_monitor_reset_hook` allow extension.
- Dependencies/integration: builds on `rv/automata.h`, `linux/rv.h`, task lists, per-CPU APIs, hash tables, RCU, and generated tracepoints named from `MONITOR_NAME`.
- Risks: behavior changes substantially with `RV_MON_TYPE`; per-object mode mixes RCU lookups, on-demand allocation, and optional `DA_SKIP_AUTO_ALLOC`. `da_event()` uses lockless CAS with bounded retries and resets the monitor on repeated races.
- Study notes: the header is effectively a template. First identify `RV_MON_TYPE`, then follow only the relevant branch. The hook mechanism is what hybrid automata reuse.
