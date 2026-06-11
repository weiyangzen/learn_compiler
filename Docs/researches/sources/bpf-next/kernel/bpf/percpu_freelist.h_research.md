# Research: sources/bpf-next/kernel/bpf/percpu_freelist.h

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/percpu_freelist.h`
- Header for the per-CPU freelist abstraction used by BPF map internals.
- Important symbols: `struct pcpu_freelist_head`, `struct pcpu_freelist`, `struct pcpu_freelist_node`, plus IRQ-safe and IRQ-disabled API variants.
- Study note: comments document the intended locking contract and are important for correct embedding.
