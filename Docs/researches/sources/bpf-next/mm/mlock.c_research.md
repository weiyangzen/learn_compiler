# Research: sources/bpf-next/mm/mlock.c

Source group: `group-004010-00b5d8cef276`
Grouped report: `Docs/researches/groups/group-004010-00b5d8cef276_research.md`

## `sources/bpf-next/mm/mlock.c`
- **Purpose:** Implements page and VMA memory locking (`mlock`, `mlock2`, `munlock`, `mlockall`, `munlockall`) and the per-folio mechanics that move mlocked memory onto the unevictable LRU state.
- **Important symbols/configuration:** `mlock_folio()`, `mlock_new_folio()`, `munlock_folio()`, `mlock_drain_local()`, `mlock_vma_pages_range()`, `mlock_fixup()`, `apply_vma_lock_flags()`, `do_mlock()`, syscall definitions, and shared-memory accounting helpers `user_shm_lock()`/`user_shm_unlock()`.
- **Dependencies:** Integrates with folio/LRU state, per-CPU `folio_batch`, `local_lock`, VM flags (`VM_LOCKED`, `VM_LOCKONFAULT`, temporary `VM_IO` use), page-table walking, mempolicy/secretmem/VMA modification helpers, RLIMIT/CAP checks, and VM statistics.
- **Integration role:** Connects userspace locking APIs to actual folio state transitions. VMAs get flag updates first; then resident pages are mlocked/munlocked through a page-table walk; future faults are controlled via VMA flags and `mm->def_flags`.
- **Notable behavior:** Mlock work is batched per CPU in `mlock_fbatch` and drained later to reduce LRU lock churn. `__mlock_folio()` / `__munlock_folio()` manage `PG_mlocked`, `PG_unevictable`, `mlock_count`, and event accounting. `mlock_vma_pages_range()` temporarily sets `VM_IO` when applying `VM_LOCKED` to prevent a double-accounting race with rmap-based mlock paths.
- **Risks:** Correctness depends on subtle interaction between `PG_mlocked`, `PG_unevictable`, `mlock_count`, and whether a folio is currently isolated from LRU. Large-folio handling is deliberately conservative: partially mapped large folios can be skipped for mlock but still allowed for munlock. Resource-limit accounting adjusts for overlap with already-locked ranges, so `mm->locked_vm` changes are not a simple range size.
- **Study notes:** Read in three layers: per-folio state machines first, per-VMA walk next, then syscall/policy logic. The temporary `VM_IO` trick in `mlock_vma_pages_range()` is one of the easiest details to miss.
