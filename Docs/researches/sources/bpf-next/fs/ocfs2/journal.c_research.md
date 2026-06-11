# Research: sources/bpf-next/fs/ocfs2/journal.c

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/journal.c`
- Purpose: wraps JBD2 for OCFS2 transactions, metadata checksum triggers, journal load/shutdown, node recovery, orphan scanning, and async post-recovery cleanup.
- Important symbols/config: transaction API centers on `ocfs2_start_trans()`, `ocfs2_commit_trans()`, `ocfs2_extend_trans()`, `ocfs2_assure_trans_credits()`, and `ocfs2_journal_dirty()`; recovery flow uses `ocfs2_recovery_thread()`, `__ocfs2_recovery_thread()`, `ocfs2_replay_journal()`, `ocfs2_recover_node()`, and `ocfs2_complete_recovery()`; checksum triggers are installed by `ocfs2_initialize_journal_triggers()` and `__ocfs2_journal_access()`.
- Dependencies/integration: tightly integrated with JBD2, DLM/super locks, system journal/localalloc/truncate/orphan/quota files, delayed workqueues, and inode metadata caches; replay-generation tracking avoids replaying a slot already recovered by another node.
- Risks/study notes: recovery is multi-phase and asynchronous by design, so slot state lives across `recovery_map`, `replay_map`, workqueue cleanup, and orphan scans; `j_trans_barrier` and `j_num_trans` gate shutdown/checkpointing; mount-local and clustered modes diverge in commit-thread and lock behavior; many paths degrade to readonly/abort on metadata IO inconsistency.
