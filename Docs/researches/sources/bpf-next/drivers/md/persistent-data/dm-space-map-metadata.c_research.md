# Research: sources/bpf-next/drivers/md/persistent-data/dm-space-map-metadata.c

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-metadata.c`
- Purpose: self-hosting metadata space-map implementation that can allocate blocks for the metadata structures that describe itself, including recursive allocation handling and threshold callbacks.
- Important symbols/configuration: `struct sm_metadata`, threshold logic, `struct bop_ring_buffer`, recursive op tracking (`recursion_count`, `uncommitted`), bootstrap ops vs normal ops, `sm_metadata_extend()`, `dm_sm_metadata_init/create/open()`.
- Dependencies: low-level ll space-map engine, transaction manager, and generic `dm_space_map` interface.
- Integration role: solves the cycle “space map metadata needs allocations managed by itself” by buffering recursive inc/dec operations and by temporarily switching to bootstrap allocation mode during initialization/extension.
- Risks: recursion handling is the core hazard. `MAX_RECURSIVE_ALLOCATIONS` bounds deferred operations; overflow becomes `-ENOMEM`. The object mutates its own ops table between bootstrap and normal behavior, so call sequencing matters. `count_is_more_than_one()` intentionally over-approximates when overflow refcounts are present.
- Study notes: `in()/out()` define the recursion protocol. `apply_bops()` commits deferred block operations only when unwinding the outermost recursion. Threshold callbacks are edge-triggered on free-space crossing, not level-triggered.
