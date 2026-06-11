# Research: sources/bpf-next/arch/mips/bcm63xx/dev-flash.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/dev-flash.c`
Purpose: detect boot flash type and register a legacy `physmap-flash` device for parallel flash only. Important symbols: `bcm63xx_detect_flash_type()`, `bcm63xx_flash_register()`, static `cfe` partition. Dependencies: strap/CS registers, MTD physmap, part probe type `"bcm63xxpart"`. Integration: board registration step for boot flash exposure. Risks/study notes: serial and NAND flash are detected but explicitly unsupported here; resource end for parallel flash is a wide fixed `0x1FFFFFFF`.
