# Research: sources/bpf-next/fs/jbd2/revoke.c

Source group: `group-003596-1fef3579c212`
Grouped report: `Docs/researches/groups/group-003596-1fef3579c212_research.md`

## `sources/bpf-next/fs/jbd2/revoke.c`
- Purpose: revoke-table implementation for both live commits and recovery, preventing stale logged metadata from replaying onto newly reused blocks.
- Important symbols: `struct jbd2_revoke_record_s` and `struct jbd2_revoke_table_s`; cache/table init/destroy helpers; `jbd2_journal_revoke()` and `jbd2_journal_cancel_revoke()` for live transactions; `jbd2_journal_write_revoke_records()` plus `write_one_revoke_record()` / `flush_descriptor()` for commit-time serialization; `jbd2_journal_set_revoke()`, `test_revoke()`, `clear_revoke()` for recovery.
- Dependencies/configuration: depends on slab caches, hash/list APIs, `journal->j_revoke_lock`, journal feature bits (`REVOKE`, `64bit`, checksum tail support), and descriptor-buffer allocation from `journal.c`.
- Integration role: transaction code calls revoke/cancel paths when blocks are freed or reused; recovery code records revoke entries then consults them before replaying descriptor data.
- Risks: the design assumes the running and committing revoke tables are separated correctly; record lookup/update is concurrency-sensitive and relies on documented ownership rules more than heavy locking; commit-time omission of revoke serialization on abort intentionally frees state without writing, which is correct but easy to misread.
- Study notes: the key invariant is “latest revoke sequence wins”; compare the live-transaction table switch (`jbd2_journal_switch_revoke_table()`) with recovery’s single-table use.
