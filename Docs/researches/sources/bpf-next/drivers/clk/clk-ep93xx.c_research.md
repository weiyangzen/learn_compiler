# Research: sources/bpf-next/drivers/clk/clk-ep93xx.c

Source group: `group-001095-5a76986eeaf4`
Grouped report: `Docs/researches/groups/group-001095-5a76986eeaf4_research.md`

## `sources/bpf-next/drivers/clk/clk-ep93xx.c`
- Purpose: Cirrus EP93xx clock controller rewrite that reconstructs PLL/fixed clocks and implements several gate/divider/double-divider clocks over syscon/regmap state.
- Important symbols/config: `struct ep93xx_clk_priv` stores fixed and register-backed clocks, lock, regmap access helper, and auxiliary-device context; major pieces are PLL derivation in `ep93xx_plls_init()`, UART and DMA gate registration, mux+ddiv video/I2S clocks, and OF provider lookup in `of_clk_ep93xx_get()`.
- Dependencies/integration/risk/study notes: integrates through auxiliary bus (`soc_ep93xx.clk-ep93xx`), regmap plus raw MMIO writes via auxiliary lock helper, and DT clock indices from `cirrus,ep9301-syscon.h`. Risks are substantial: several `ret` values are overwritten without checks during probe, some init writes force-enable/reset divider state, the code mixes fixed clocks and custom clocks indexed across two namespaces, and comments admit missing IrDA handling.
