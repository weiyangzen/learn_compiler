# Research: sources/bpf-next/arch/arm/include/asm/edac.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/edac.h`
Purpose: ARM implementation of EDAC atomic scrubbing. The single helper `edac_atomic_scrub()` uses `ldrex/strex` to atomically read-write each word for ARMv6+, allowing hardware ECC correction without races from IRQ/DMA/SMP. Integration role is EDAC software scrubbing support. Risks/study: the loop is a no-op on pre-v6, and only word-granular handling is visible.
