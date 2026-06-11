# Research: sources/bpf-next/rust/kernel/alloc/kvec/errors.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/alloc/kvec/errors.rs`
Purpose: small error layer for capacity/index-sensitive `Vec` operations that do not allocate: `PushError<T>`, `RemoveError`, and `InsertError<T>`.
Important symbols: all errors implement `fmt::Debug`; `InsertError` distinguishes `IndexOutOfBounds` from `OutOfCapacity`, while `PushError` and `InsertError` preserve the rejected element for recovery.
Dependencies/integration: converts to kernel `Error` via `From<...> for Error`, always mapping to `EINVAL` rather than `ENOMEM`, which matches the semantic that the vector is full or the index is invalid, not that the system allocator failed.
Risks/study notes: callers must not collapse these into generic allocation failures; the element-preserving error types are part of the API contract for no-realloc insertion/push paths.
