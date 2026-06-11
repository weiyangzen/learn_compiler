# Research: sources/bpf-next/rust/kernel/block/mq/operations.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/block/mq/operations.rs`
Purpose: converts an `Operations` trait impl into a C `blk_mq_ops` vtable and handles the Rust/C callback boundary.
Important symbols: trait `Operations` with required `queue_rq`, `commit_rqs`, `complete`, optional `poll`; `OperationsVTable<T>` callback set; `init_request_callback` initializes per-request Rust refcount state in private data.
Dependencies/integration: talks to `Request`, `RequestDataWrapper`, `ARef`, `ForeignOwnable`, and blk-mq C callbacks. `queue_rq_callback` is the critical path: it seeds request refcount state, constructs `ARef<Request<T>>`, borrows queue data, and calls `Request::start_unchecked`.
Risks/study notes: correctness depends on the four-state request ownership protocol described across this file and `request.rs`. Any mismatch between C request lifetime and Rust refcount transitions would break soundness; `queue_rq_callback` and `complete_callback` are the main places to study.
