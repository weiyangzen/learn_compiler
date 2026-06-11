# Research: sources/bpf-next/kernel/time/tick-sched.h

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/tick-sched.h`
- Purpose: internal definitions for `tick_sched` state and tick-device mode.
- Important symbols/config: `enum tick_device_mode`, `struct tick_device`, `TS_FLAG_*` bit definitions, `struct tick_sched` fields, prototypes for `tick_setup_sched_timer()`, `tick_sched_timer_dying()`, and broadcast-oneshot control.
- Dependencies: hrtimer types, broadcast config guards.
- Integration role: shared state contract between `tick-common.c`, `tick-oneshot.c`, and `tick-sched.c`.
- Risks: many fields are updated in interrupt-disabled contexts or under seqcount/atomic rules; readers need to respect those access patterns from the implementation files.
- Study notes: use this as a field map while tracing `tick-sched.c`; the comments capture which fields belong to idle entry, tick stop, idle exit, and full-dynticks logic.
