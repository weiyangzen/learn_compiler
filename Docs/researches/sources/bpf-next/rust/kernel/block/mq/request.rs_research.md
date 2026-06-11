# Research: sources/bpf-next/rust/kernel/block/mq/request.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/block/mq/request.rs`
Purpose: Rust wrapper for blk-mq `struct request` with explicit Rust-side refcounting in the request private-data area.
Important symbols: `Request<T>`, `RequestDataWrapper { refcount }`, `aref_from_raw`, `start_unchecked`, `try_set_end`, `end_ok`, `complete`, `wrapper_ptr`, and `AlwaysRefCounted` impl.
Dependencies/integration: used by blk-mq operations and tag-set plumbing; relies on `bindings::blk_mq_rq_to_pdu`, `blk_mq_start_request`, `blk_mq_end_request`, and remote completion helpers.
Risks/study notes: the refcount state machine is the core ABI contract: `0` block layer owns, `1` Rust owns/no `ARef`, `2+` active `ARef`s. `end_ok` only succeeds when it can atomically transition `2 -> 0`; otherwise completion must defer because another `ARef` exists.
