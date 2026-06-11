# Research: sources/binutils-gdb/sim/common/sim-events.c

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-events.c`
- Purpose: simulator event queue and watchpoint manager, covering cycle-based timers, wallclock timers, PC watchpoints, host-memory watchpoints, and core-memory watchpoints.
- Important symbols: `sim_events_install/init/resume/suspend`, scheduling APIs, `sim_events_tick/tickn/slip/process/preprocess`, watch constructors, and internal `sim_event` queues (`queue`, `watchpoints`, `watchedpoints`, `held`).
- Dependencies/integration: uses `STATE_EVENTS(sd)`, `sim_core_read_buffer`, endian conversion macros, tracing, signal masking, and integrates tightly with the engine/main loop.
- Risks: `sim_watch_valid` has obvious copy/paste bugs for `watch_sim_le_{2,4,8}` because all three read with `WATCH_SIM(1, ...)`; `sim_events_schedule_after_signal` writes into `held[nr_held]` before overflow checking; uninstall is a stub with `FIXME`.
- Study notes: the design guarantees at least one poll event stays scheduled, so the queue should never become empty during normal operation; watchpoints are moved to a separate list so each is processed at most once per cycle.
