# Research: sources/bpf-next/drivers/clk/meson/t7-pll.c

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/meson/t7-pll.c`
- Purpose/integration: T7 PLL provider split by multiple compatibles (`amlogic,t7-gp0-pll`, `t7-gp1-pll`, `t7-hifi-pll`, `t7-pcie-pll`, `t7-mpll`, `t7-hdmi-pll`, `t7-mclk-pll`). Each compatible selects a different `meson_clkc_data` block exposing the corresponding `clk_hw` array.
- Important details/risks: Major symbols are the PLL DCO/divider pairs, specialized init register sequences, `t7_pcie_pll_init_regs` with strict enable ordering/delays, and the T7-only MCLK PLL subtree (`mclk_pll`, `mclk_0/1`). Risk is concentrated in hardware-specific register semantics: GP1/MCLK use different multiplier ranges and lock bits, PCIe PLL requires exact sequencing, and the multiple compatible strings mean DT wiring must match the intended PLL block precisely.
