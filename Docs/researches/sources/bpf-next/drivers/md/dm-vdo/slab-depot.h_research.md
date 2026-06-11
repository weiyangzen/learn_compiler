# Research: sources/bpf-next/drivers/md/dm-vdo/slab-depot.h

Source group: `group-002090-a809c4b5107b`
Grouped report: `Docs/researches/groups/group-002090-a809c4b5107b_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/slab-depot.h`
- Purpose: public data model and API for the slab depot subsystem; declares slab, journal, scrubber, allocator, and depot structures plus lifecycle/allocation entry points.
- Key symbols/configuration: `struct slab_journal`, `reference_block`, `vdo_slab`, `slab_scrubber`, `block_allocator`, `slab_depot`; constants `BLOCK_ALLOCATOR_VIO_POOL_SIZE` and `BLOCK_ALLOCATOR_REFCOUNT_VIO_POOL_SIZE`; state enums `reference_status`, `slab_rebuild_status`, `block_allocator_drain_step`, `slab_depot_load_type`.
- Dependencies/integration: includes async/admin/recovery primitives (`admin-state.h`, `completion.h`, `recovery-journal.h`, `vio.h`, `wait-queue.h`) and stats/types headers; exposes all cross-module APIs used by the rest of dm-vdo.
- Risks/study notes: layout here matters because `.c` code assumes single-thread-per-zone ownership rather than fine-grained locks. Many fields are mutable state machines or lock surrogates (`slab_journal_lock`, `summary_state`, `dirty_slab_journals`), so understanding field invariants is prerequisite to reading the implementation.
