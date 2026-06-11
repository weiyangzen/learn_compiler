# Research: sources/bpf-next/drivers/md/dm-bio-prison-v2.h

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/dm-bio-prison-v2.h`
- Purpose: Public API and type definitions for v2 bio prison.
- Important symbols/configuration: `struct dm_cell_key_v2` mirrors v1 range identity. `struct dm_bio_prison_cell_v2` carries lock state (`exclusive_lock`, `exclusive_level`, `shared_count`, `quiesce_continuation`) plus queued bios. Function comments document ownership and whether the preallocated cell was consumed.
- Dependencies/integration: Requires DM metadata types, bios, RB-trees, and workqueues. Consumers use it as a lock/quiesce primitive around overlapping block ranges.
- Risks: The API depends heavily on caller interpretation of return values (`bool` vs `int`) and cell ownership. Misunderstanding “granted vs detained” or “returning ownership of cell” will leak or double-free cells.
- Study notes: Read the comments closely; they define the lock protocol more clearly than the implementation names do.
