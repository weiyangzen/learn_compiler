# Research: sources/bpf-next/kernel/locking/qspinlock.h

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/qspinlock.h`
- Purpose: shared qspinlock helper definitions for native and paravirt slowpaths.
- Important symbols/config: `_Q_MAX_NODES`, `_Q_PENDING_LOOPS`, `struct qnode`, `encode_tail()`, `decode_tail()`, `grab_mcs_node()`, `clear_pending()`, `clear_pending_set_locked()`, `xchg_tail()`, `queued_fetch_set_pending_acquire()`, and `set_locked()`. Behavior diverges on `_Q_PENDING_BITS == 8`.
- Dependencies: depends on asm-generic qspinlock and MCS definitions plus per-CPU helpers.
- Integration role: centralizes lock-word manipulation primitives and tail encoding so both native and PV code share the same queue-state conventions.
- Risks: there are two lock-word layouts depending on pending-bit width; callers assume these helpers provide the exact acquire/release or relaxed semantics documented in comments.
- Study notes: read this in parallel with `qspinlock.c`; it explains many of the opaque transitions like `p,*,* -> n,*,*`.
