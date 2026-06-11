# Research: sources/bpf-next/arch/powerpc/include/asm/dcr-regs.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/dcr-regs.h`
Purpose: shared DCR/SDR/CPR register offsets and bitfields for IBM/AMCC 4xx families. It is a common hardware register catalog.
Key symbols/config: `DCRN_CPR0_*`, `DCRN_SDR0_*`, `SDR0_*`, SRAM controller offsets/bitfields, L2 cache DCR definitions, I2O/DMA and reset register constants, memory queue bits.
Integration/risk/study: Pure constant/offset header. Drivers and board code rely on these values matching silicon manuals exactly.
