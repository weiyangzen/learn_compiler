# Research: sources/bpf-next/mm/mmap_lock.c

Source group: `group-004011-d38a90c8496a`
Grouped report: `Docs/researches/groups/group-004011-d38a90c8496a_research.md`

## `sources/bpf-next/mm/mmap_lock.c`
- Purpose: tracing and advanced locking around `mmap_lock`, especially per-VMA read/write locking under RCU and careful fault-time VMA lookup/stack expansion.
- Important symbols/config: trace wrappers under `CONFIG_TRACING`; per-VMA lock machinery under `CONFIG_PER_VMA_LOCK` (`__vma_start_write()`, `lock_vma_under_rcu()`, `lock_next_vma()`); fault helper under `CONFIG_LOCK_MM_AND_FIND_VMA` (`lock_mm_and_find_vma()`).
- Key dependencies: `vm_refcnt`/`vm_lock_seq` protocol, `mm->mm_lock_seq`, `rcuwait`, Maple Tree iterators, `mmap_lock_speculate_try_begin()/retry()`, lockdep helpers, exception tables for kernel faults.
- Integration role: enables fast speculative VMA reads without taking full `mmap_lock`, while preserving correctness when writers exclude readers. `lock_mm_and_find_vma()` is the page-fault-facing helper that upgrades to write lock if stack growth is needed.
- Risks: detached-VMA handling is subtle (`-EAGAIN` retry paths, `vm_mm` instability, `mmgrab/mmdrop` workaround); sequence checks can intentionally produce false negatives/positives for performance, so fallback paths must remain correct.
- Study notes: understand the state machine around `VM_REFCNT_EXCLUDE_READERS_FLAG` first, then read `vma_start_read()` and `lock_vma_under_rcu()`. The comments explain the required memory-ordering guarantees better than the code alone.
