# Research: sources/bpf-next/net/sched/act_gate.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/act_gate.c`
- Purpose: time-aware gate action implementing scheduled open/close windows with optional per-entry octet budgets.
- Important symbols: timer helpers `gate_get_start_time()`, `gate_start_timer()`, `gate_timer_func()`; `tcf_gate_act()` enforces current gate state and max-octet budget; config parsing is built around `struct tcf_gate_params` and nested entry parsing (`parse_gate_list()` / `parse_gate_entry()`); offload export uses `tcf_gate_offload_act_setup()`.
- Dependencies/configuration: hrtimers, clock-id to `tk_offsets` resolution, tc action core, `FLOW_ACTION_GATE` offload representation.
- Integration role: provides TSN-style gating behavior in tc, with schedule entries stored as a list and a timer advancing between them.
- Risks: timer/base-time/clock changes require careful cancellation and restart; create is invalid with an empty entry list; packets can be dropped either because the gate is closed or because the current entry exceeded its octet budget; state is lock-protected and time-sensitive.
- Study notes: the runtime state (`current_gate_status`, `current_close_time`, `next_entry`) matters as much as the configured schedule.
