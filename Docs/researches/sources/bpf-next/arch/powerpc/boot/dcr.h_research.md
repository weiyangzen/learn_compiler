# Research: sources/bpf-next/arch/powerpc/boot/dcr.h

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/dcr.h`
Purpose: DCR access and register-definition header for 4xx/44x boot code. Key symbols: `mfdcr/mtdcr/mfdcrx/mtdcrx`, SDRAM/EBC/CPC/CPR/SDR accessor macros, many register/bit definitions. Dependencies: inline assembly and PowerPC DCR architecture. Role: binary-tooling-critical hardware ABI surface used by memory/clock/console fixup code. Risks/study: values are architecture-specific; wrong SoC use or endian misunderstanding would directly corrupt low-level register programming.
