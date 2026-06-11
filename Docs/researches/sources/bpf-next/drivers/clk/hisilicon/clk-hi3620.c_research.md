# Research: sources/bpf-next/drivers/clk/hisilicon/clk-hi3620.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk-hi3620.c`
Purpose: large early-boot Hi3620 clock tree initialization file with fixed-rate/factor/mux/divider/gate clocks plus a custom MMC clock implementation for sampling/drive timing control.

Important symbols/configuration: many parent-name arrays, `hi3620_fixed_rate_clks`, `hi3620_fixed_factor_clks`, `hi3620_mux_clks`, `hi3620_div_clks`, `hi3620_separated_gate_clks`, early init function `hi3620_clk_init()` via `CLK_OF_DECLARE`, custom MMC structs `hisi_mmc_clock` / `clk_mmc`, MMC ops `mmc_clk_*`, and second init hook `hi3620_mmc_clk_init()`.

Dependencies: HiSilicon shared clock helpers, OF early-init APIs, raw MMIO, common clock framework.

Integration role: builds the SoC clock tree very early from DT, then separately exposes MMC bus-interface clocks with custom rate/timing semantics for the pctrl block.

Risks: `mmc_clk_determine_rate()` mutates `req` but returns `-EINVAL`, which is unusual and may rely on caller behavior; custom MMC timing programming uses hard-coded sampling/drive/divider values keyed to a few discrete rates only. Many initializers are `__initdata`, so runtime mutation is not expected.

Study notes: the file has two layers: generic declarative clock registration for most clocks, and bespoke MMC timing logic because plain divider clocks are insufficient.
