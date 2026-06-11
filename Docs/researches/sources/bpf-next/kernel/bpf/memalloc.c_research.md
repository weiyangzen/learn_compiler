# Research: sources/bpf-next/kernel/bpf/memalloc.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/memalloc.c`
- BPF-specific allocator for contexts where normal `kmalloc()` is unsafe or too expensive, with per-CPU free lists, irq_work refill/drain, and RCU/RCU-tasks-trace deferred freeing.
- Key symbols: `struct bpf_mem_cache`, `bpf_mem_alloc_init()`, `bpf_mem_alloc_destroy()`, `bpf_mem_alloc()/free()/free_rcu()`, `bpf_mem_cache_alloc*()`, refill/drain helpers, and destructor registration via `bpf_mem_alloc_set_dtor()`.
- Risks/study notes: concurrency model is the main content here: IRQ disabling, per-CPU `active` counters, NMI-safe llist usage, and two-stage RCU freeing are all critical; allocator supports fixed-size single-cache mode and multi-bucket mode up to 4096 bytes; teardown must account for in-flight callbacks and may defer barriers to workqueue context.
