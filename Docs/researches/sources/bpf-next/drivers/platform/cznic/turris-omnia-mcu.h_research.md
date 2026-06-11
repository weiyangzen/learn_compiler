# Research: sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu.h

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu.h`
- Purpose: shared private header describing MCU driver state and feature-specific registration hooks.
- Important symbols: `struct omnia_mcu` aggregates board info, GPIO/IRQ state, RTC alarm state, watchdog, TRNG, and keyctl signing data under feature ifdefs; exported registration prototypes with stubbed fallbacks.
- Dependencies/config: many subsystem headers are included because this struct is the feature integration hub.
- Integration role: compile-time contract between `...-base.c` and the optional feature source files.
- Risks: `struct omnia_mcu` layout changes significantly by config, so code must use feature-guarded fields carefully; cached-signature/public-key buffers are security-relevant state in core memory.
- Study notes: reading this header first makes the per-feature files easier to place.
