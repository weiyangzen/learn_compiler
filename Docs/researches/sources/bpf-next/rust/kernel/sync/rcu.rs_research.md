# Research: sources/bpf-next/rust/kernel/sync/rcu.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/sync/rcu.rs`
Purpose: minimal RAII wrapper for kernel RCU read-side locking. Important symbols: `Guard(NotThreadSafe)`, `Guard::new/unlock`, `Default`, `Drop`, and `read_lock()`, all directly wrapping `rcu_read_lock/unlock`. Integration role: evidence object for APIs that require current-thread/CPU RCU protection. Risks/study notes: the guard is intentionally `!Send`; `unlock(self)` is just an explicit early-drop pattern, not a separate C unlock call.
