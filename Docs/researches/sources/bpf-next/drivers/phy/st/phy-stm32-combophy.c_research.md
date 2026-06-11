# Research: sources/bpf-next/drivers/phy/st/phy-stm32-combophy.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/st/phy-stm32-combophy.c`
- Purpose: STM32MP25 ComboPHY driver that can be claimed as PCIe or USB3 and programs syscfg/PLL behavior accordingly.
- Important symbols: `stm32_combophy_xlate()` enforces one phandle arg (`PHY_TYPE_PCIE`/`PHY_TYPE_USB3`) and forbids pad clock use with USB3; `stm32_combophy_pll_init()` derives refclk/PLL settings from actual clock rate, optional SSC, optional impedance/vswing/rx-equalizer DT properties; suspend/resume `NOIRQ` hooks disable/restore clocks for wakeup.
- Dependencies/config: clocks `"apb"`, `"ker"`, optional `"pad"`; exclusive `"phy"` reset; syscfg regmap found by compatible `"st,stm32mp25-syscfg"`; optional IRQ for wakeup if `wakeup-source` is set.
- Integration role: central mux/config and PLL bring-up layer for STM32MP25 PCIe or USB3 consumers.
- Risks/study notes: `combophy->type` is mutable global state set by xlate, so one provider supports one selected role at a time. Property validation is strict and returns `-EINVAL` for out-of-range impedance/vswing/equalizer values. Runtime PM bookkeeping is manual and intertwined with init/exit.
