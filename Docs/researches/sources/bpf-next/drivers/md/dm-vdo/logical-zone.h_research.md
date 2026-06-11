# Research: sources/bpf-next/drivers/md/dm-vdo/logical-zone.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/logical-zone.h`
- Purpose: declares logical-zone data structures and public operations.
- Important symbols/config:
  - `struct logical_zone`: embeds completion, per-zone maps/state, flush-generation fields, active write list, allocation-zone rotation fields, and linked-list pointer to next zone.
  - `struct logical_zones`: owner `vdo`, action manager, flexible array of zones.
- Dependencies/integration:
  - Depends on admin-state, `int_map`, and VDO core types.
- Risks:
  - Several fields are read by foreign threads (`oldest_active_generation`, `notifying`); callers must respect synchronization conventions from the `.c`.
- Study notes:
  - `lbn_operations` is only declared here; semantics of entries live elsewhere.
