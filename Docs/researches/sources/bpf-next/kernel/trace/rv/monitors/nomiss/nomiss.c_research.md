# Research: sources/bpf-next/kernel/trace/rv/monitors/nomiss/nomiss.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/nomiss/nomiss.c`
Purpose/integration: implements a per-object hybrid automaton enforcing that deadline tasks/servers do not miss completion relative to replenishment/deadline behavior. It registers under parent `rv_deadline` and attaches to scheduler, syscall, task creation/exit, and deadline-specific tracepoints.  
Symbols/config/deps: key pieces are `deadline_thresh` module param, `DEADLINE_NS()`, HA callbacks `ha_get_env()`, `ha_verify_*()`, `ha_setup_invariants()`, and handlers for `sched_dl_*`, `sched_switch`, `sched_wakeup`, and `sys_enter`. It relies heavily on `deadline.h` helpers, `rv/ha_monitor.h`, generated `nomiss.h`, and DA helpers like `da_handle_event()`/`da_handle_start_run_event()`.  
Risks/study notes: correctness depends on mapping task/server runtime events into the right synthetic entity ID; `handle_sys_enter()` dynamically creates/resets monitor instances around policy transitions and can miss unsupported syscalls by design; comments note a deliberate abuse of `da_handle_start_run_event()` for `dl_server_stop`, so that transition model is worth checking when debugging.
