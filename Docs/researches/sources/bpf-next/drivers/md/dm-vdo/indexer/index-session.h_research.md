# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/index-session.h

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/index-session.h`
- Purpose: defines session-owned stats, suspend/load context, and `struct uds_index_session`.
- Important symbols: cacheline-aligned `session_stats`, `enum index_suspend_status`, `struct index_load_context`, and session fields for state, active index, callback queue, request draining, and parameters.
- Integration/risk: the layout shows what is shared across worker threads; stats use lockless `READ_ONCE/WRITE_ONCE` patterns, while session state depends on mutex discipline not enforced by the type system.
