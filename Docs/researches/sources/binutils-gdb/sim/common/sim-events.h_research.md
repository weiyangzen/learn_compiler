# Research: sources/binutils-gdb/sim/common/sim-events.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-events.h`
- Purpose: public API and timing model documentation for the event system.
- Important symbols: `struct _sim_events`, `sim_event_handler`, scheduling/watch/deschedule APIs, tick/process helpers, and elapsed/remaining time queries.
- Dependencies/integration: used by simulator run loops and by subsystems that need deferred callbacks or conditional watch triggers.
- Risks: correctness depends on callers following the documented preprocess/tick/process sequencing; `MAX_NR_SIGNAL_SIM_EVENTS` defaults to only `2`, so signal-side scheduling capacity is intentionally tiny.
- Study notes: the header’s timeline comment is important; “delta 0” means “next queue processing point”, not “after the next instruction”.
