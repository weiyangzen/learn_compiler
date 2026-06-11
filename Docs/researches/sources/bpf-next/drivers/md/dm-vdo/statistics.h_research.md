# Research: sources/bpf-next/drivers/md/dm-vdo/statistics.h

Source group: `group-002090-a809c4b5107b`
Grouped report: `Docs/researches/groups/group-002090-a809c4b5107b_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/statistics.h`
- Purpose: defines the statistics schema exported by VDO, including allocator, journal, slab summary, refcount, block map, bio, memory, and index counters.
- Key symbols/configuration: `STATISTICS_VERSION = 36`; small component structs (`commit_statistics`, `slab_journal_statistics`, `slab_summary_statistics`, `ref_counts_statistics`) and the top-level `struct vdo_statistics`.
- Dependencies/integration: depends only on `types.h`; `slab-depot.c` fills the allocator/refcount/slab-journal/slab-summary portions via `vdo_get_slab_depot_statistics`.
- Risks/study notes: this is effectively an ABI/reporting contract. Field order, sizes, and the version constant are compatibility-sensitive; adding/reordering fields would affect consumers that expect versioned layouts.
