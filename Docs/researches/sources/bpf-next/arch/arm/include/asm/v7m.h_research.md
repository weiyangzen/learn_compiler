# Research: sources/bpf-next/arch/arm/include/asm/v7m.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/v7m.h`
Purpose: memory-mapped register and bit definitions for ARMv7-M cores, including SCB, MPU, cache ops, and exception return formats. Key symbols/config: SCS/SCB register offsets, `EXC_RET_*`, cache maintenance register offsets, PMSA MPU MMIO offsets, and `armv7m_restart()`. Dependencies/integration: used by M-class boot, exception, cache, and MPU code. Risks/study notes: this is M-class-specific and structurally separate from classic CP15-based ARM code.
