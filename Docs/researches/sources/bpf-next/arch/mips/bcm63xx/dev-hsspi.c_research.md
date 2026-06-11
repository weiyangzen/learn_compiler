# Research: sources/bpf-next/arch/mips/bcm63xx/dev-hsspi.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/dev-hsspi.c`
Purpose: register BCM63xx high-speed SPI controller on supported SoCs. Important symbols: `bcm63xx_hsspi_register()`, static `"bcm63xx-hsspi"` device/resources. Dependencies: regset address/IRQ helpers, CPU ID gating (6328/6362 only). Integration: board registration always calls it, function self-filters by SoC. Study note: this is distinct from the normal SPI controller in `dev-spi.c`.
