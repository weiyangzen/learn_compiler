# Research: sources/bpf-next/drivers/clk/nxp/clk-lpc18xx-creg.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/nxp/clk-lpc18xx-creg.c`
- Purpose: 1 kHz / 32 kHz clock support backed by the LPC18xx/43xx configuration register block.
- Important symbols: `struct clk_creg_data`, `clk_creg_32k_*` prepare ops, `clk_creg_1k_recalc_rate()`, early init `lpc18xx_creg_clk_init()`, runtime probe `lpc18xx_creg_clk_probe()`.
- Dependencies: parent syscon regmap, OF/provider APIs, platform driver for late registration.
- Integration role: performs early registration of the 32 kHz source so dependents can resolve it during boot, then later adds the derived 1 kHz clock once the platform driver probes.
- Risks: 32 kHz prepare hardcodes `msleep(2500)` due to lack of status bits, so enable is very expensive. Probe registers the 1 kHz clock with `clk_register_creg_clk(NULL, ...)` rather than devm ownership.
- Study notes: this is a two-phase provider: early `CLK_OF_DECLARE_DRIVER` plus built-in platform driver to complete the clock set.
