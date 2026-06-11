# Research: sources/bpf-next/drivers/md/dm-vdo/recovery-journal.h

Source group: `group-002089-e8282f9a7c92`
Grouped report: `Docs/researches/groups/group-002089-e8282f9a7c92_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/recovery-journal.h`
Purpose: defines the recovery journal contract, core data structures, and public API for journaling, reference locking, drain/resume, statistics, and replay-related metadata access.

Important symbols/configuration: `enum vdo_zone_type` partitions lock ownership among admin, journal, logical, and physical actors. `struct lock_counter` stores both per-zone aggregate counts (`atomic_t *logical_zone_counts`, `*physical_zone_counts`) and per-zone/per-lock reference arrays (`u16 *logical_counters`, `*physical_counters`, `*journal_counters` plus `journal_decrement_counts`). `struct recovery_journal_block` is the in-memory buffered journal block with `entry_waiters`, `commit_waiters`, `write_waiter`, `entries_in_commit`, and the write `vio`. `struct recovery_journal` holds global sequencing (`block_map_head`, `slab_journal_head`, `tail`, `append_point`, `commit_point`), state (`admin_state`, `reaping`, `adding_entries`), wait queues, counters, statistics, and a flexible array `blocks[]`. Inline helpers `vdo_get_recovery_journal_block_number()` and `vdo_compute_recovery_journal_check_byte()` encode the circular-log addressing/check-byte scheme.

Dependencies: includes admin state, constants, encodings, flush, statistics, wait queues, numeric/types, and Linux list support. Many referenced types are opaque here (`struct slab_depot`, `struct block_map`, `struct vio`, `struct vdo_completion`) and are implemented elsewhere.

Integration role: this header is the interface boundary between journal users and the journal implementation. External subsystems acquire/release journal block references, release per-entry locks after metadata application, open the journal once depot/block-map are ready, and query statistics/current usage for persistence or diagnostics. The long file comment is also the best visible design summary for journaling and reaping semantics.

Risks: multiple fields are concurrency-sensitive but not self-synchronizing in the type definition; safe use depends on the single-threaded journal model and the helper functions in `.c`. The header comment mentions some behaviors in generalized terms, but the concrete implementation has additional states such as read-only cleanup and suspended lock notification. `pending_decrement_count` is present in `struct recovery_journal` but not exercised in the visible implementation, so it is worth checking whether it is vestigial or used elsewhere.

Study notes: read the top-level DOC block carefully before the `.c`; it explains why the journal maintains both durable blocks and lock counters. The API surface naturally groups into lifecycle (`decode`, `free`, `open`, `drain`, `resume`), mutation (`add_entry`, acquire/release reference/entry lock), persistence (`record_recovery_journal`), and observability (`get_*`, `dump_*`).
