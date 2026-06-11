# Research: sources/bpf-next/arch/csky/include/asm/cmpxchg.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/cmpxchg.h`
- Purpose: SMP compare-exchange and exchange primitives for csky.
- Key symbols: `arch_xchg_relaxed`, `arch_cmpxchg_relaxed`, `arch_cmpxchg_acquire`, `arch_cmpxchg`, `arch_cmpxchg_local`; LL/SC loops plus 8-bit emulation via `cmpxchg_emu_u8`.
- Dependencies/integration: relies on `ldex.w/stex.w`, barrier macros, and asm-generic fallback for !SMP.
- Risks: size handling only covers 1/2/4 bytes in selected paths; memory-order semantics are hand-coded in asm.
- Study notes: complements `atomic.h`; this is the other half of csky synchronization primitives.
