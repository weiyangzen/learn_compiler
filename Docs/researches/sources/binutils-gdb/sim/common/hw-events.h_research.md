# Research: sources/binutils-gdb/sim/common/hw-events.h

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-events.h`
- Purpose: public declarations for hardware-scoped event scheduling.
- Important symbols: opaque `struct hw_event`, `hw_event_callback`, scheduling/descheduling/time query APIs.
- Dependencies/integration: exposed through `hw-main.h` for use by device models like `pal`.
- Risks/study notes: tracing variants accept nullable printf-style format strings; callers must keep `struct hw *` alive until the event fires or is descheduled.
