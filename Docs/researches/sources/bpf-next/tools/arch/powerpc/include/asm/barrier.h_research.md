# Research: sources/bpf-next/tools/arch/powerpc/include/asm/barrier.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/powerpc/include/asm/barrier.h`
- Purpose: powerpc memory-ordering primitives for tools code.
- Important symbols and deps: full barriers `mb/rmb/wmb` via `sync`; on `__powerpc64__`, also `smp_lwsync`, `smp_store_release`, `smp_load_acquire`.
- Integration/risk/study notes: comments document why only `sync` satisfies non-SMP/device ordering. The 64-bit-only acquire/release helpers mean behavior is intentionally narrower on 32-bit builds.
