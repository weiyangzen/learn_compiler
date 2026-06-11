# Research: sources/bpf-next/include/linux/objpool.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/objpool.h`
- Purpose: lockless per-CPU ring-array multi-producer/multi-consumer object pool for preallocated objects.
- Important symbols/config: `struct objpool_slot`, `struct objpool_head`, init/fini/drop/free APIs, inline `objpool_pop()`/`objpool_push()` with IRQ disable and per-CPU probing, and initialization/finalization callback typedefs.
- Dependencies/integration: depends on atomics, refcounting, CPU masks, IRQ helpers, and SMP primitives; intended for high-contention or interrupt-context object allocation where regular allocators are too costly or disallowed.
- Risks/study notes: correctness relies on subtle acquire/release ordering around `head`, `tail`, and `last`; capacity is fixed; reclamation after `objpool_fini()` requires external quiescence guarantees, explicitly called out for asynchronous users like kretprobes.
