# Research: sources/bpf-next/arch/loongarch/include/asm/barrier.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/barrier.h`
Defines LoongArch `dbar` hint encodings and all core memory-barrier primitives. Important symbols are `DBAR`, completion/ordering hint constants, `mb/rmb/wmb`, SMP barriers, `__WEAK_LLSC_MB`, speculation helper `array_index_mask_nospec`, and `__smp_store_mb` with AMO swap special-casing for 4/8-byte stores. This is central to ordering semantics across atomics, futexes, and IRQ code; study byte-size fallbacks carefully because only 4/8-byte stores get atomic swap barriers.
