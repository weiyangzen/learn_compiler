# Research: sources/bpf-next/kernel/futex/core.c

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/futex/core.c`
- Purpose: foundational futex infrastructure: hash tables, key derivation, private per-mm futex hash support, timeout setup, robust-list cleanup, futex exit/exec cleanup, and common queue primitives.
- Important symbols/config: global hash metadata `__futex_data`; per-mm private hash `struct futex_private_hash`; keying via `get_futex_key()`; bucket selection via `__futex_hash()` / `futex_hash()`; cleanup paths `futex_exec_release()` / `futex_exit_release()`; robust teardown `exit_robust_list()` and compat variant; optional fault injection under `CONFIG_FAIL_FUTEX`; optional per-mm private hash resizing under `CONFIG_FUTEX_PRIVATE_HASH`; NUMA/mempolicy placement under `CONFIG_FUTEX_MPOL`.
- Dependencies: mm (`struct mm_struct`, mmap locks, GUP, folios, anon/file mappings), inode lifetime/RCU, per-cpu refcounting, robust futex ABI structs, rtmutex/PI hooks, wait queues, prctl interface (`futex_hash_prctl()`), and exit hooks from `fork.c`.
- Integration role: every futex op passes through key generation and bucket lookup here. `futex_mm_init()` initializes per-mm hash state during `mm_init()`, and `futex_hash_free()` tears it down during mm destruction. Queue helpers like `futex_q_lock()` / `__futex_unqueue()` underpin wait/wake/requeue/PI code in other files.
- Risks: this file contains most of the subsystem’s lifetime and concurrency complexity. Notable sharp edges are page/mapping races in `get_futex_key()`, private-hash switchover using RCU plus dual per-cpu/atomic refcounts, robust-list walking of user memory, and exit-time PI cleanup. Incorrect ordering can produce lost wakeups, stale hash pointers, or user/kernel state divergence.
- Study notes: read in layers: `get_futex_key()` first, then hashing (`__futex_hash()`), then queue primitives, then robust/exit cleanup, then private-hash allocation/refcount migration. The big conceptual split is global hash vs optional per-mm private hash.
