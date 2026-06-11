# Research: sources/bpf-next/fs/dlm/requestqueue.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/requestqueue.c`
- Purpose: queues normal DLM messages received while a lockspace is stopped for recovery, then replays or purges them later.
- Important symbols: `struct rq_entry`, `dlm_add_requestqueue()`, `dlm_process_requestqueue()`, `dlm_purge_requestqueue()`.
- Dependencies: `dlm_receive_message_saved()`, membership/removal checks, directory mode checks, recovery flags/locks in `struct dlm_ls`.
- Integration role: buffers in-flight user-level lock messages across recovery windows so transport can continue while lock processing is suspended.
- Risks: replay occurs under periodic unlock/reschedule windows and can abort if locking stops again; purge rules are semantic, not just age-based, especially for directory operations and no-directory mode.
- Study notes: each queued message stores a truncated `recover_seq` and an inline copy of variable-length `m_extra`.
