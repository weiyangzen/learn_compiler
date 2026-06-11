# Research: sources/bpf-next/arch/arc/include/asm/barrier.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/barrier.h`
Defines ARC memory barriers. ARCv2 gets `dmb`-based `mb/rmb/wmb`; ARCompact gets only heavy `sync` as full `mb`, with generic fallbacks supplying SMP wrappers. Integration role is foundation for locking, atomics, MMIO, and context switch ordering. Study note: ARCv2 comments explicitly distinguish local vs SMP semantics.
