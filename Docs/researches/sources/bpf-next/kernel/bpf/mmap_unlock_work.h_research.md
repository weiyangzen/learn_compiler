# Research: sources/bpf-next/kernel/bpf/mmap_unlock_work.h

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/mmap_unlock_work.h`
- Helper for safely deferring `mmap_read_unlock()` to irq_work when current context has IRQs disabled.
- Key symbols: `struct mmap_unlock_irq_work`, `bpf_mmap_unlock_get_irq_work()`, `bpf_mmap_unlock_mm()`, and per-CPU `mmap_unlock_work`.
- Risks/study notes: PREEMPT_RT always forces fallback behavior; correctness depends on lockdep bookkeeping via `rwsem_release()` when unlock is deferred.
