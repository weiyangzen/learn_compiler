# Research: sources/bpf-next/arch/mips/include/asm/mips-boards/maltaint.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-boards/maltaint.h`
Purpose: interrupt numbering layout for Malta across classic and EIC styles. It defines ISA base IRQs, CPU interrupt offsets, and Soc-it Classic/EIC base ranges and offsets; dependencies are minimal. Integration is mapping board/platform interrupt sources into Linux IRQ numbers; study note: the same logical sources have different numbers in classic versus EIC mode, so consumers must use the right namespace.
