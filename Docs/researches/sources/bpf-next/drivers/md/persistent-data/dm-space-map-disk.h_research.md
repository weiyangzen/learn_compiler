# Research: sources/bpf-next/drivers/md/persistent-data/dm-space-map-disk.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-disk.h`
- Purpose: public constructor declarations for the disk-backed space-map variant.
- Important symbols/configuration: `dm_sm_disk_create()` and `dm_sm_disk_open()`.
- Dependencies: opaque `dm_space_map`, `dm_transaction_manager`, and `dm_block_t`.
- Integration role: exposes the non-self-hosted space-map implementation used when a transaction manager manages some other structure’s allocation state.
- Risks: header notes two-phase construction due to the cyclic dependency between transaction manager and space map.
- Study notes: unlike metadata space maps, this variant is created/opened directly rather than via an `init` plus separate create/open sequence.
