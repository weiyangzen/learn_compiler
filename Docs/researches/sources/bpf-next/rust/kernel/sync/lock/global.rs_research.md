# Research: sources/bpf-next/rust/kernel/sync/lock/global.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/sync/lock/global.rs`
Purpose: supports statically allocated global locks and globally lock-protected side data. Important symbols: `GlobalLockBackend`, `GlobalLock`, `GlobalGuard`, `GlobalLockedBy`, `global_lock!`, and `global_lock_inner!`; dependencies are generic `Lock`, `Guard`, `LockedBy`, `UnsafeCell`, and `LockClassKey`. Integration role: bridges Rust static items to kernel lock initialization patterns, especially module-global mutex/spinlock state initialized once in module init. Risks/study notes: `GlobalLock::new/init` are unsafe because the backend type must be unique and `init` must run exactly once before use; `GlobalLockedBy` relies on the global lock’s uniqueness rather than per-instance ownership checks.
