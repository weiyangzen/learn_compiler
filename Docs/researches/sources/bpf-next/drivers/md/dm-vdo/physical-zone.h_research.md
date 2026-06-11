# Research: sources/bpf-next/drivers/md/dm-vdo/physical-zone.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/physical-zone.h`
- Purpose: physical-zone and PBN-lock declarations.
- Important symbols/config:
  - `enum pbn_lock_type`: read, write, block-map-write.
  - `struct pbn_lock`: implementation pointer, holder count, fragment lock count, provisional-reference flag, increment-limit, claimed-counter.
  - `struct physical_zone` / `struct physical_zones`.
  - Inline helper: `vdo_pbn_lock_has_provisional_reference()`.
- Dependencies/integration:
  - Relies on core `types.h`; implementation details live in `.c`.
- Risks:
  - `fragment_locks` semantics are declared but not exercised in the visible subset; consumers must coordinate elsewhere.
- Study notes:
  - Read-lock increment budgeting is built into the lock object, not external metadata.
