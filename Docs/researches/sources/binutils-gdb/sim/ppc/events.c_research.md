# Research: sources/binutils-gdb/sim/ppc/events.c

Source group: `group-000637-b75d8efcd23a`
Grouped report: `Docs/researches/groups/group-000637-b75d8efcd23a_research.md`

## `sources/binutils-gdb/sim/ppc/events.c`
- Purpose: simulator event queue implementation with cycle-based scheduling and a secondary signal-safe holding queue.
- Important symbols: `event_entry`, `event_queue`, `event_queue_schedule`, `event_queue_schedule_after_signal`, `event_queue_deschedule`, `event_queue_tick`, `event_queue_process`, `event_queue_time`; `sim_events_poll` periodically calls `sim_io_poll_quit`.
- Time model: queue time is represented by `time_of_event` plus `time_from_event`; current time is `time_of_event - time_from_event`. Events are stored sorted by absolute `time_of_event`.
- Dependencies: `basics.h`, `events.h`, tracing/assertion infrastructure, `sigprocmask` when available, `sim_io_poll_quit`.
- Integration role: drives deferred simulator actions and host I/O polling; `event_queue_init` always seeds a polling event so the queue never becomes permanently empty during normal use.
- Risks: comment explicitly notes absolute time overflow beyond roughly `2^62`; signal handling is only masked around held-queue splicing, so this is signal-safe but not generally thread-safe; correctness depends on callers using `tick` and `process` in the intended two-phase order.
- Study notes: the critical logic is `insert_event_entry` plus `update_time_from_event`. `schedule_after_signal` stores a delta in `time_of_event` temporarily, then `event_queue_tick` converts it into a real absolute insertion.
