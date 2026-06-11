# Research: sources/bpf-next/drivers/clk/mmp/clk-pxa1908-apmu.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-pxa1908-apmu.c`
- Purpose: platform driver for PXA1908 APMU clocks, covering PLL1 gate bits and SDH mix/gate clocks, and also instantiating an auxiliary `"power"` device.
- Important symbols: `pll1_gate_clks[]` uses plain `clk_register_gate`; `sdh_mix_config` uses `DEFINE_MIX_REG_INFO(3, 8, 2, 6, 11)`; `devm_auxiliary_device_create(&pdev->dev, "power", NULL)` is unusual for a clock driver.
- Dependencies/integration: DT compatible `"marvell,pxa1908-apmu"`; depends on `mmp_clk_register_mix()` and generic gate registration; exported clocks expect parents like `pll1_416`, `pll1_624`.
- Risks/study notes: mix clocks are registered but not added to `clk_table`, so consumers must reference them by name; the auxiliary power device suggests runtime coupling to a separate power-controller driver not visible here.
