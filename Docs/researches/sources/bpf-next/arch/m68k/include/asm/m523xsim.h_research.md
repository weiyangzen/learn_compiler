# Research: sources/bpf-next/arch/m68k/include/asm/m523xsim.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/m523xsim.h`
Purpose: ColdFire 523x SIM register/IRQ/GPIO/peripheral definitions. Important symbols are dual interrupt controller bases `MCFICM_INTC0/1`, `MCFINT_*` source numbers, `MCF_IRQ_*` vectors, SDRAM, reset, UART/FEC/QSPI/DMA/PIT/EPORT/GPIO bases, and pin-assignment registers. Integration role is the hardware namespace for 523x platform support. Risk/study note: the generic GPIO aliases hide a large banked GPIO layout, so pin mapping studies need the specific bank symbols, not just `MCFGPIO_PODR`.
