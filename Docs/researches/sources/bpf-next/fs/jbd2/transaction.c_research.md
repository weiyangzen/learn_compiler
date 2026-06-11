# Research: sources/bpf-next/fs/jbd2/transaction.c

Source group: `group-003596-1fef3579c212`
Grouped report: `Docs/researches/groups/group-003596-1fef3579c212_research.md`

## `sources/bpf-next/fs/jbd2/transaction.c`
- Purpose: handle and transaction machinery for attaching filesystem operations to running JBD2 transactions, enforcing credit limits, managing buffer state transitions, and coordinating inode/data ordering.
- Important symbols: transaction cache init/free; `jbd2__journal_start()`, `jbd2_journal_start_reserved()`, `jbd2_journal_extend()`, `jbd2__journal_restart()`, `jbd2_journal_stop()` implement handle lifecycle; `do_get_write_access()`, `jbd2_journal_get_write_access()`, `get_create_access()`, `get_undo_access()` govern buffer entry into a transaction; `jbd2_journal_dirty_metadata()` marks metadata for logging; `jbd2_journal_forget()` and `jbd2_journal_invalidate_folio()` handle truncation/freeing; inode helpers track ordered-data write/wait ranges.
- Dependencies/configuration: depends on `journal.c` commit controls, revoke APIs, `buffer_head` and folio APIs, lock/wait infrastructure, tracepoints, and memory-allocation context switching with `memalloc_nofs_save()/restore()`.
- Integration role: this is the front-door API used by journaling filesystems; it translates per-operation intent into transaction membership, log credits, journal-head attachment, and eventual commit triggering.
- Risks: many correctness properties depend on state-machine transitions across `b_transaction`, `b_next_transaction`, `b_jlist`, `b_frozen_data`, and `b_committed_data`; credit accounting and reserved-handle accounting are easy regression points; lockless fast path `jbd2_write_access_granted()` is barrier-sensitive; truncate/forget paths intentionally preserve ordering against committing transactions and are subtle.
- Study notes: a useful reading order is handle start/stop, then write-access paths, then buffer list helpers (`__jbd2_journal_file_buffer()`, `__jbd2_journal_refile_buffer()`), then inode/truncate helpers.
