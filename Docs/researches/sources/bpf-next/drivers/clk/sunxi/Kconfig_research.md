# Research: sources/bpf-next/drivers/clk/sunxi/Kconfig

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi/Kconfig`
Purpose: legacy Allwinner clock-driver configuration menu, separate from the newer `sunxi-ng` CCU framework. Important symbols/config: `CLK_SUNXI`, `CLK_SUNXI_CLOCKS`, and legacy PRCM toggles for `SUN6I`, `SUN8I`, and `SUN9I`; help text explains these exist for DT backward compatibility. Dependencies/integration: controls compilation of files under `drivers/clk/sunxi/`. Risks/study notes: comments explicitly distinguish old one-node-per-provider DT style from newer `CONFIG_SUNXI_CCU` deployments.
