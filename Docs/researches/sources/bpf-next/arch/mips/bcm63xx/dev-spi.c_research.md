# Research: sources/bpf-next/arch/mips/bcm63xx/dev-spi.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/dev-spi.c`
Purpose: register the standard BCM63xx SPI controller with SoC-specific driver name and MMIO size. Important symbols: `bcm63xx_spi_register()`, `"bcm6348-spi"` vs `"bcm6358-spi"` naming. Dependencies: CPU ID gating, regset/IRQ helpers. Integration: board registration always invokes it. Risks/study notes: unsupported on 6328/6345; exact bound is chosen by chipset family, so a wrong CPU ID would mis-size resources.
