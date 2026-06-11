# Research: sources/bpf-next/kernel/bpf/percpu_freelist.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/percpu_freelist.c`
- Generic per-CPU freelist implementation with local push/pop fast paths and cross-CPU fallback when local lock acquisition fails.
- Key symbols: `pcpu_freelist_init/destroy`, `pcpu_freelist_push`, `pcpu_freelist_populate`, `__pcpu_freelist_pop`, and lockless-ish head operations guarded by `rqspinlock_t`.
- Risks/study notes: callers choose IRQ-safe vs IRQ-disabled variants; cross-CPU fallback loops until a lock is acquired, prioritizing progress over fairness; `populate` distributes elements roughly evenly across possible CPUs.
