# Research: sources/bpf-next/arch/um/kernel/time.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/time.c`
Purpose: UML clocksource/clockevent implementation plus optional time-travel simulation modes. Important symbols: `time_travel_mode`, scheduler/shared-memory state, `time_travel_*` request/update/event functions, `timer_handler()`, `um_timer()`, `timer_read()`, `um_setup_timer()`, `read_persistent_clock64()`, setup parsers for `time-travel` and `time-travel-start`. Dependencies: host timer and poll/socket APIs, IRQ/timer core, sysfs for external broadcast messages, `deliver_alarm()`, and many shared `um_timetravel_*` structures. Integration role: central timing subsystem for normal UML and deterministic simulation modes, including external scheduler coordination. Risks/study notes: this is one of the highest-complexity files; shared-memory vs message-based external modes have different invariants, recursion around IRQ-disabled event delivery is subtle, and comments explicitly note possible deadlock/busy-loop hazards in inf-cpu/external modes.
