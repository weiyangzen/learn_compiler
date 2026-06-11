# Research: sources/bpf-next/rust/kernel/block/mq/tag_set.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/block/mq/tag_set.rs`
Purpose: pinned wrapper for `struct blk_mq_tag_set`.
Important symbols: `TagSet<T>`, `TagSet::new`, `raw_tag_set`, and pinned drop calling `blk_mq_free_tag_set`.
Dependencies/integration: builds a C tag set with `OperationsVTable::<T>::build()`, queue depth/count parameters, and `cmd_size = size_of::<RequestDataWrapper>()` so each C request has enough private data for Rust bookkeeping.
Risks/study notes: `struct blk_mq_tag_set` contains list linkage and must stay pinned; the safety-critical detail is matching `cmd_size` with the request-private wrapper expected by `request.rs` and `operations.rs`.
