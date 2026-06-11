# Research: sources/bpf-next/rust/kernel/sync/refcount.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/sync/refcount.rs`
Purpose: safe wrapper for kernel `refcount_t` with saturation semantics preserved. Important symbols: `Refcount(Opaque<refcount_t>)`, `new`, `as_atomic`, `set`, `inc`, `dec`, `dec_and_test`; dependencies are `Opaque`, `Atomic<i32>`, `build_assert!`, and refcount bindings. Integration role: Rust-side ownership/lifetime helpers can use kernel-hardened refcount operations rather than plain atomics. Risks/study notes: `as_atomic` deliberately bypasses refcount protections and is discouraged; `new` only asserts nonnegative initial values, while all overflow/underflow behavior is delegated to kernel refcount rules and WARN paths.
