# Research: sources/bpf-next/arch/arm/include/asm/barrier.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/barrier.h`
Purpose: defines ARM instruction, memory, SMP, DMA, and speculation barriers. Key configuration points are architecture/version selection for `isb/dsb/dmb`, optional heavy barriers via `CONFIG_ARM_HEAVY_MB`, and Spectre-related `array_index_mask_nospec()` plus `csdb()`. Depends on inline assembly and later pulls in `asm-generic/barrier.h`; it is foundational for synchronization, cache/TLB maintenance, atomics, and MMIO ordering across the arch code. Risks/study: behavior varies sharply by CPU generation and config, and non-SMP/non-bufferable builds degrade some barriers to compiler barriers only.
