# Research: sources/bpf-next/include/linux/ptr_ring.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/ptr_ring.h`
Purpose: lock-based single-producer/single-consumer-optimized pointer FIFO implementation with resize support. Important symbols are `struct ptr_ring`, produce/consume/full/empty helpers in normal/irq/bh/any forms, batching logic, `ptr_ring_unconsume()`, resize helpers, and init/cleanup allocation wrappers using `kvmalloc_array_noprof`. Integration is performance-sensitive queueing infrastructure; major risks are lock-ordering rules (consumer lock nests producer lock during resize), lockless-empty/full caveats, memory-ordering correctness via `smp_wmb`/`READ_ONCE`, and destroy-callback requirements on overflow/cleanup paths.
