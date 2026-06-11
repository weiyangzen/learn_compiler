# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_spi.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_spi.h`
Purpose: public registration hook for the standard SPI block. `bcm63xx_spi_register()` depends on `bcm63xx_io.h` and `bcm63xx_regs.h`, so the implementation is expected to use direct register access and SoC-specific register layouts. Risks/study: this SPI core has multiple hardware variants defined in `bcm63xx_regs.h`, so registration must select the right register geometry.
