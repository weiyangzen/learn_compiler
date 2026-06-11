# Research: sources/bpf-next/arch/mips/include/asm/barrier.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/barrier.h`
Purpose: MIPS memory/barrier and I/O ordering primitives. Key symbols: `__sync()`, `rmb()`, `wmb()`, `fast_iob()`, `mb()/iob()`, `smp_llsc_mb()`, `nudge_writes()`, `sync_ginv()`. Dependencies/integration: mixes `sync` instruction families, uncached reads from `CKSEG1`, optional `wbflush()`, and special-case CPU workarounds. Risks/study: I/O ordering is platform-sensitive (`IP28`, Octeon, write-buffered CPUs); LL/SC ordering helpers are config- and erratum-dependent.
