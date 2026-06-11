# Research: sources/bpf-next/arch/m68k/include/asm/parport.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/parport.h`
Purpose: m68k-specific hooks for `parport_pc.c`. Key symbols: `insl/outsl` remaps, `parport_pc_find_nonpci_ports()`, Q40 gating via `MACH_IS_Q40`. Integration/risk/study: intentionally narrow header; no DMA or IRQ autoprobing support.
