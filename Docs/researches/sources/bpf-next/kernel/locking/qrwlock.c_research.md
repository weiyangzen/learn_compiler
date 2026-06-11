# Research: sources/bpf-next/kernel/locking/qrwlock.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/qrwlock.c`
- Purpose: queued rwlock slowpaths for reader/writer spinlocks.
- Important symbols/config: `queued_read_lock_slowpath()` and `queued_write_lock_slowpath()`. State lives in `lock->cnts` with `_QW_LOCKED`, `_QW_WAITING`, and `_QR_BIAS`, plus `wait_lock`.
- Dependencies: uses atomic counter manipulation, `arch_spin_lock()` on `wait_lock`, interrupt-context detection, and lock contention tracing.
- Integration role: supplements fastpaths defined elsewhere by handling contended readers/writers; readers queue behind `wait_lock` while writers mark waiting and then transition to locked once readers drain.
- Risks: interrupt-context reader behavior is special-cased and bypasses queue sleeping semantics; writer waiting flag controls reader admission, so wrong bit semantics would break fairness.
- Study notes: this file is intentionally small; most meaning comes from the bit layout/macros in architecture/generic rwlock headers.
