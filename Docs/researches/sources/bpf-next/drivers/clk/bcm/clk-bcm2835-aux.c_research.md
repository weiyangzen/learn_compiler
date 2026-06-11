# Research: sources/bpf-next/drivers/clk/bcm/clk-bcm2835-aux.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-bcm2835-aux.c`
Purpose: tiny auxiliary-clock provider for BCM2835 AUX block gates (`aux_uart`, `aux_spi1`, `aux_spi2`). Important symbols: register offsets `BCM2835_AUXIRQ`/`BCM2835_AUXENB`, probe-local onecell allocation, and three `clk_hw_register_gate()` calls. Dependencies: one unnamed parent clock obtained via `devm_clk_get(dev, NULL)`, MMIO resource 0, and DT binding enum `bcm2835-aux.h`. Integration/risk/study notes: the driver assumes all AUX clocks share the same parent and gate register; it uses devm allocation for metadata but plain provider registration, with no explicit remove path because it is a built-in platform driver.
