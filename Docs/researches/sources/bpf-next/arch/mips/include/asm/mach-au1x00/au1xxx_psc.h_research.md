# Research: sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1xxx_psc.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1xxx_psc.h`
Comprehensive register/bit definition header for the Alchemy PSC blocks across AC97, I2S, SPI, and SMBus modes. It starts with common PSC select/control registers, then defines mode-specific offsets, status/event/mask bits, typed MMIO layouts for I2S/SPI, transfer-width/baud/slot/word-length helpers, and protocol-control flags. Dependencies are minimal because this is mostly symbolic hardware description; integration role is a shared datasheet-to-code layer for multiple PSC protocol drivers. Risks/study notes: one hardware block multiplexes several protocol personalities, so mode selection and register interpretation must stay consistent.
