# Research: sources/bpf-next/drivers/md/dm-vdo/slab-depot.c

Source group: `group-002090-a809c4b5107b`
Grouped report: `Docs/researches/groups/group-002090-a809c4b5107b_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/slab-depot.c`
- Purpose: core implementation of VDO slab management. It owns slab journals, reference-count blocks, slab summary writes, allocator queues, recovery/scrubbing, depot load/drain/resume, and resize registration.
- Key symbols/configuration: journal lifecycle (`initialize_journal_state`, `add_entries`, `commit_tail`, `reap_slab_journal`, `update_tail_block_location`); refcount mutation (`update_reference_count`, `adjust_reference_count`, `vdo_modify_reference_count`, `vdo_allocate_block`); recovery/scrub (`load_slab_journal`, `load_reference_blocks`, `apply_journal_entries`, `scrub_slabs`); depot/allocator lifecycle (`vdo_decode_slab_depot`, `vdo_load_slab_depot`, `vdo_prepare_slab_depot_to_allocate`, `vdo_drain_slab_depot`, `vdo_resume_slab_depot`, `vdo_prepare_to_grow_slab_depot`).
- Dependencies/integration: heavily tied to `admin-state`, `completion`, `wait-queue`, `vio`/`bio`, `priority-table`, `recovery-journal`, `action-manager`, and `dm_kcopyd`; thread confinement is explicit, with per-zone allocator threads and admin/journal-thread orchestration through the action manager.
- Risks/study notes: correctness depends on subtle ordering/flush rules (`REQ_PREFLUSH` before summary/refcount writes, flush before reap), lock-count accounting across `journal->locks`, and state-machine gates (`WAITING_FOR_RECOVERY`, scrubbing/rebuilding/draining). Watch the partial-write path, replay/rebuild distinctions, and persisted assumptions like fullness-hint encoding and the zero-byte scan optimization.
