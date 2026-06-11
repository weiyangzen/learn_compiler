# Research: sources/bpf-next/fs/ext4/ext4_jbd2.c

Source group: `group-003568-3baba52ee95c`
Grouped report: `Docs/researches/groups/group-003568-3baba52ee95c_research.md`

## `sources/bpf-next/fs/ext4/ext4_jbd2.c`
- Purpose: implementation of the ext4-to-jbd2 bridge for transaction start/stop, metadata access, revoke/forget behavior, and journal-related error handling.
- Important symbols/configuration:
  - Mode selection: `ext4_inode_journal_mode()` decides between journal/ordered/writeback data modes using inode type, flags, encryption, and mount options.
  - No-journal fast path: `ext4_get_nojournal()`, `ext4_put_nojournal()`, and the small-integer handle convention.
  - Transaction lifecycle: `__ext4_journal_start_sb()`, `__ext4_journal_stop()`, `__ext4_journal_start_reserved()`, `__ext4_journal_ensure_credits()`.
  - Error and abort path: `ext4_journal_check_start()`, `ext4_journal_abort_handle()`, `ext4_check_bdev_write_error()`.
  - Metadata mutation hooks: `__ext4_journal_get_write_access()`, `__ext4_journal_get_create_access()`, `__ext4_handle_dirty_metadata()`, `__ext4_forget()`.
- Dependencies:
  - Includes `ext4_jbd2.h`; depends on `ext4.h` types/macros, jbd2 APIs, tracepoints, block-device writeback errseq, buffer-head state, and ext4 error-reporting helpers.
- Integration role:
  - Central policy layer between ext4 operations and the generic journal: ext4 code does not call raw jbd2 directly for these common cases.
  - Applies ext4-specific semantics around aborted journals, emergency read-only state, metadata checksum triggers, and non-journal fallback behavior.
- Risks:
  - The no-journal handle encoding uses `current->journal_info` as a refcount masquerading as a pointer; misuse of `ext4_handle_valid()` would be catastrophic.
  - `__ext4_forget()` has subtle behavior differences for journaled data, metadata, and revoke paths; mistakes here can break replay safety.
  - `__ext4_handle_dirty_metadata()` has two distinct persistence paths depending on journaling presence; synchronous inode handling and error propagation differ.
- Study notes:
  - This file is mostly policy, not heavy data-structure logic. Read it alongside the macros in `ext4_jbd2.h`.
  - The most important mental model is: ext4 chooses transaction scope and safety rules; jbd2 provides logging machinery.
  - Tracepoints at transaction start make this file a useful observation point for runtime behavior.
