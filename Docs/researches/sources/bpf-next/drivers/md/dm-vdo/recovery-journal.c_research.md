# Research: sources/bpf-next/drivers/md/dm-vdo/recovery-journal.c

Source group: `group-002089-e8282f9a7c92`
Grouped report: `Docs/researches/groups/group-002089-e8282f9a7c92_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/recovery-journal.c`
Purpose: implements the VDO recovery journal runtime: in-memory tail buffering, on-disk journal block writes, waiter release, block reaping, drain/resume, and read-only fallback. The file is the concrete state machine behind the API in `recovery-journal.h`.

Important symbols/configuration: `RECOVERY_JOURNAL_RESERVED_BLOCKS` sizes the in-memory block pool conservatively from `MAXIMUM_VDO_USER_VIOS`. `lock_counter` state (`LOCK_COUNTER_STATE_*`) coordinates notification when a journal block becomes fully unreferenced. Core flows are `vdo_add_recovery_journal_entry()`, `assign_entries()`, `write_blocks()/write_block()`, `complete_write()`, `reap_recovery_journal()`, and `vdo_release_recovery_journal_block_reference()`. Journal capacity is computed by `vdo_get_recovery_journal_length()`, which reserves up to 1/4 of on-disk blocks, capped by `RECOVERY_JOURNAL_RESERVED_BLOCKS`. Sequence-number rollover is guarded in `set_journal_tail()` with a read-only transition at `1ULL << 48`.

Dependencies: relies heavily on VDO infrastructure from `completion.h`, `wait-queue.h`, `vio.h`, `io-submitter.h`, `encodings.h`, `block-map.h`, `slab-depot.h`, `data-vio.h`, and admin/read-only helpers from `vdo.h`. Linux atomics, memory barriers, `bio`, and intrusive lists underpin concurrency and I/O completion.

Integration role: this is the bridge between front-end data remap activity (`data_vio`) and durable metadata ordering. It batches logical mapping updates into journal blocks, delays block-map/slab-journal reaping via per-block reference counts, advances block-map era on tail advancement, and exposes drain/resume hooks for admin-state transitions. It also tracks usage counters (`logical_blocks_used`, `block_map_data_blocks`) that repair later seeds from journal state.

Risks: correctness depends on subtle ordering between plain `u16` counters, `atomic_t` zone counts, and explicit barriers (`smp_rmb`, `smp_mb__before_atomic`, `smp_mb__after_atomic`, `smp_wmb`). `initialize_lock_counter()` allocates several arrays but this function itself does not clean up partial allocation on failure; callers currently route through `vdo_free_recovery_journal()`, so lifetime coupling matters. `notify_commit_waiters()` and `recycle_journal_blocks()` intentionally stop at partially committed/filled blocks, so any invariant break in block ordering can stall reclamation. Read-only mode is a major alternate path; `check_for_drain_complete()` explicitly flushes waiters and recycles blocks differently there.

Study notes: trace one entry end-to-end through `vdo_add_recovery_journal_entry()` -> `assign_entry()` -> `add_queued_recovery_entries()` -> `write_block()` -> `complete_write()` -> `continue_committed_waiter()`. Then separately trace reaping through `vdo_release_journal_entry_lock()` / external `vdo_release_recovery_journal_block_reference()` into `reap_recovery_journal_callback()` and `finish_reaping()`. The file assumes a single journal thread for most structure mutation; `assert_on_journal_thread()` marks the intended execution model.
