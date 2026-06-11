# Research: sources/bpf-next/arch/m68k/include/asm/mcfqspi.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mcfqspi.h`
Purpose: platform-data ABI for the ColdFire QSPI driver. Key symbols: `struct mcfqspi_cs_control`, `struct mcfqspi_platform_data`. Integration/risk/study: driver expects software-controlled chip select rather than using the four hardware CS lines; `select`/`deselect` are required callbacks.
