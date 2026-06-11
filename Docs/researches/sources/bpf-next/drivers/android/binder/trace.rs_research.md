# Research: sources/bpf-next/drivers/android/binder/trace.rs

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/binder/trace.rs`
- **Purpose:** Thin Rust wrappers over binder tracepoints declared via `declare_trace!`.
- **Important symbols/config:** Trace wrappers like `trace_ioctl`, `trace_transaction`, `trace_transaction_fd_send`, `trace_command`, `trace_return`; `raw_transaction()` casts `&Transaction` to the C tracepoint payload type.
- **Dependencies:** `kernel::tracepoint`, kernel C bindings (`rust_binder_transaction`, `task_struct`), `Task`, and the Rust `Transaction` type.
- **Integration role:** Centralizes Rust-to-tracepoint calls used by thread/transaction code so tracing stays type-safe-ish at the Rust boundary.
- **Risks:** Pointer casts rely on the `Transaction` object remaining valid for the call; `to_errno()` collapses `Result` into an integer trace payload, so only errno-level failure detail is preserved.
- **Study notes:** Compare these wrappers directly against `binder_trace.h` to understand the mixed Rust/C tracing ABI.
