# Research: sources/bpf-next/arch/sparc/include/asm/sbi.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/sbi.h`
Purpose: SBI (sun4d SBus Interface) register layout and accessor helpers. `struct sbi_regs` maps MMIO state, macros define register offsets and interrupt-state layout, and inline functions use ASI control space for acquire/release, target-ID programming, and slot config access. Integration is with sun4d bus and IRQ plumbing via `obio.h`; risk is direct `swapa/sta/lda` use against device registers and encoded interrupt masks.
