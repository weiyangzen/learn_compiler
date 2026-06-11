# Research: sources/bpf-next/arch/arc/include/asm/io.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/io.h`
ARC MMIO and port-I/O interface. It defines endian-aware raw read/write primitives, repeated access helpers that tolerate unaligned buffers, ordering wrappers with `__iormb/__iowmb`, and native vs fixed-endian relaxed/full APIs. Dependencies include ISA-dependent barriers and endian conversion helpers. Risks: correct device ordering depends on using the non-relaxed wrappers, and big-endian behavior is explicitly byte-swapped for device-register semantics.
