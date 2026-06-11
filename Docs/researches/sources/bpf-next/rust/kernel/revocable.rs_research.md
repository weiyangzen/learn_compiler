# Research: sources/bpf-next/rust/kernel/revocable.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/revocable.rs`
- Purpose: wrapper for objects whose accessibility can be revoked at runtime, using RCU to keep pre-existing readers alive until grace period completion.
- Important symbols: `Revocable<T>`, `RevocableGuard<'_, T>`, `try_access`, `try_access_with_guard`, `try_access_with`, `revoke`, `revoke_nosync`, `PinnedDrop`; storage uses `Opaque<T>` plus `AtomicBool`.
- Integration/risk/study notes: depends on `sync::rcu` and `bindings::synchronize_rcu`; correctness hinges on `is_available` plus RCU read-side critical sections. Relaxed atomics are intentional but subtle; callers must not sleep while holding access guards, and `revoke_nosync` is unsafe because concurrent readers would cause use-after-free.
