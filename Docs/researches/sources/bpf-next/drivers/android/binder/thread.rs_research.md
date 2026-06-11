# Research: sources/bpf-next/drivers/android/binder/thread.rs

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/binder/thread.rs`
- **Purpose:** Rust-side binder thread model. Owns per-thread looper state, local work queue, transaction stack participation, binder `write/read/poll` handling, and transaction payload translation/copy.
- **Important symbols/config:** `Thread`, `InnerThread`, `PushWorkRes`, looper flags (`LOOPER_*`), scatter-gather helpers (`ScatterGatherState`, `ScatterGatherEntry`, `PointerFixupEntry`, `UnusedBufferSpace`), `ThreadError`.
- **Dependencies:** Deeply coupled to `Process`, `Transaction`, allocation types (`Allocation`, `AllocationView`, `NewAllocation`), kernel sync/list/uaccess primitives, LSM binder hooks, and trace helpers.
- **Integration role:** This is the main per-thread binder driver execution path. `write()` parses BC_* commands, `read()` emits BR_* work, `copy_transaction_data()` translates embedded binder/fd/buffer objects into a target-process allocation, and `push_work`/`get_work*` bridge thread-local and process-global queues.
- **Risks:** Most correctness risk is in scatter-gather parent fixup validation and object translation; malformed offsets, overflow, or stale ancestor tracking would corrupt target buffers. Concurrency is subtle around `current_transaction`, `looper_need_return`, dead-thread handling, and reuse of singleton `ThreadError` work items.
- **Study notes:** Read in this order: `write_read()` -> `write()/read()` -> `transaction*()` -> `copy_transaction_data()` -> `translate_object()`/`apply_sg()`. The exported names `rust_binder_waitlcl` and `rust_binder_wait` are ABI/debugging relevant.
