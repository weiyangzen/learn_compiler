# Research: sources/bpf-next/drivers/clk/mvebu/ap806-system-controller.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/ap806-system-controller.c`
- Purpose: exposes AP806/AP807 SAR-derived fixed clocks: two cluster PLL clocks, a fixed 1.2 GHz clock, and derived MSS/SDIO/AP-DCLK clocks.
- Important symbols: SAR parsing helpers `ap806_get_sar_clocks()` and `ap807_get_sar_clocks()`; shared probe `ap806_syscon_common_probe()`; legacy vs new DT binding support.
- Dependencies/integration: uses parent syscon regmap to read `AP806_SAR_REG`; DT compatibles `"marvell,ap806-system-controller"`, `"marvell,ap806-clock"`, `"marvell,ap807-clock"`.
- Risks/study notes: clock unregister path mislabels `ap806_clks[5]` as a fixed factor even though it is registered as fixed rate; global static `ap806_clks[]` means only one instance is expected.
