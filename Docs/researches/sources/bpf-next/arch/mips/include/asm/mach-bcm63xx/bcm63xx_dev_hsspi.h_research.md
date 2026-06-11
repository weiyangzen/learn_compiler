# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_hsspi.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_hsspi.h`
Purpose: declaration for high-speed SPI controller registration. The only public symbol is `bcm63xx_hsspi_register()`, making this a narrow integration point from board init into the HSSPI driver. Risks/study: absence of init attributes or platform data suggests the implementation must derive everything from CPU tables and registers.
