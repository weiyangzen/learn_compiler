# Research: sources/bpf-next/arch/mips/include/asm/mips-boards/malta.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-boards/malta.h`
Purpose: Malta board address map and controller helper header. Key symbols include GT/Bonito/MSC port-base helpers, GIC/GCMP/CPC/MSC register bases, RTC/SMSC Super I/O register numbers, `MALTA_JMPRS_REG`, and `malta_dt_shim()`; dependencies are `ioremap`, GT/MSC accessors, and other board headers. Integration is Malta early boot, port-IO setup, DT shim selection, and peripheral configuration; risk is heavy dependence on runtime `ioremap()` in inline helpers plus multiple possible system-controller backends.
