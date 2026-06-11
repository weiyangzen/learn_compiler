# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/switchdev.h

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/switchdev.h`
- **Purpose:** Export header for switchdev miss-violation handling.
- **Key symbols:** Single prototype `mv88e6xxx_handle_miss_violation()`.
- **Dependencies/integration:** Depends on `chip.h` types and is intended for callers handling ATU violation interrupts/events.
- **Risks:** None in the header itself; semantics live entirely in `switchdev.c`.
- **Study notes:** Very small API surface.
