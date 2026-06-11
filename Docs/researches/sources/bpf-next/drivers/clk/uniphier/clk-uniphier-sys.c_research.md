# Research: sources/bpf-next/drivers/clk/uniphier/clk-uniphier-sys.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/uniphier/clk-uniphier-sys.c`
Purpose: large static UniPhier system-clock catalog covering many SoCs, with PLL-derived fixed factors, gates, muxes, NAND/eMMC/USB/SATA/AIO/etc. clocks, and CPU gear definitions. Important configuration is embedded in macros such as `UNIPHIER_CLK_FACTOR`, `UNIPHIER_CLK_GATE`, `UNIPHIER_CLK_CPUGEAR`, and several SoC-specific helper macros that encode register addresses, divisors, and exported indices. Integration role: this is the primary match-data source for `"socionext,uniphier-*-clock"` and related compatibles handled by `clk-uniphier-core.c`. Risks/study notes: the data doubles as ABI because onecell indices are stable exports to DT consumers; many names are internal parents (`idx = -1`), so tracing a leaf clock often requires walking these arrays rather than looking only at exported indices.
