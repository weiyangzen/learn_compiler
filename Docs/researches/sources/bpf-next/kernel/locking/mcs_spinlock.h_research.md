# Research: sources/bpf-next/kernel/locking/mcs_spinlock.h

Source group: `group-003920-692d805656d2`
Grouped report: `Docs/researches/groups/group-003920-692d805656d2_research.md`

## `sources/bpf-next/kernel/locking/mcs_spinlock.h`
- Purpose: generic MCS queue spinlock API and default architecture hooks.
- Important symbols: `arch_mcs_spin_lock_contended()` defaults to `smp_cond_load_acquire()`, and `arch_mcs_spin_unlock_contended()` defaults to `smp_store_release()`. Public inline APIs are `mcs_spin_lock()` and `mcs_spin_unlock()`.
- Algorithm: each waiter provides a local `struct mcs_spinlock` node. Acquisition initializes the node, atomically swaps it into the tail with `xchg()`, links from predecessor via `prev->next`, and spins only on `node->locked`. Unlock either clears the tail with `cmpxchg_release()` if no successor exists, or waits for `node->next` and hands off by setting `next->locked`.
- Dependencies/integration: relies on `asm/mcs_spinlock.h` for the node definition and any arch overrides. Memory-ordering comments are explicit: `xchg()` provides the full barrier/transitive ordering needed for lock acquisition, while release/acquire on the contended path is sufficient for normal lock semantics.
- Risks/study notes: the header explicitly warns that `mcs_spin_unlock()` plus a subsequent `mcs_spin_lock()` on another CPU is not a full cross-CPU barrier on many architectures; callers needing that must use `smp_mb__after_unlock_lock()`. The local-node lifetime is critical because successors spin on fields inside the caller-provided node.
