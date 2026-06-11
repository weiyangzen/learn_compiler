# Research: sources/bpf-next/include/linux/journal-head.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/journal-head.h`
- Purpose: defines `struct journal_head`, the per-`buffer_head` JBD/JBD2 attachment carrying journaling state and list links.
- Important symbols: `tid_t`, `transaction_t`, `struct journal_head` fields like `b_jcount`, `b_jlist`, `b_modified`, `b_frozen_data`, `b_transaction`, checkpoint links, and trigger pointers.
- Dependencies: `spinlock_t`, forward declarations for `buffer_head`, JBD2 trigger types, and `transaction_s`.
- Integration role: glue object between the buffer cache and the journal’s transaction/checkpoint machinery.
- Risks: comments make clear that different fields require different locks (`jbd_lock_bh_journal_head`, `b_state_lock`, `j_list_lock`); accidental unlocked access can corrupt journal lists or buffer state.
- Study notes: `b_frozen_data` and `b_committed_data` explain how JBD2 preserves metadata snapshots across commit and allocation/deallocation races.
