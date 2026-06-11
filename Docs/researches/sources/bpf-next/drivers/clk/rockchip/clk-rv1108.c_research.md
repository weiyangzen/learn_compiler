# Research: sources/bpf-next/drivers/clk/rockchip/clk-rv1108.c

Source group: `group-001169-760bb3e7779c`
Grouped report: `Docs/researches/groups/group-001169-760bb3e7779c_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rv1108.c`

- Purpose: RV1108 CRU driver for an older Rockchip SoC, defining PLLs, one-core ARM clocking, multimedia/peripheral trees, MMC sample/drive clocks, soft-reset support, and a protected critical-clock list.
- Important symbols/configuration: `rv1108_pll_rates` is extensive for `apll`/`gpll`; `rv1108_cpuclk_rates` and `rv1108_cpuclk_data` describe a single-core armclk with alternate/main parent switching; `rv1108_clk_branches` mixes `COMPOSITE`, `FACTOR`, `INVERTER`, `MMC`, and numerous domain-local pre-clocks such as `aclk_vio0_pre`, `hclk_vio_pre`, `aclk_periph`; `rv1108_critical_clocks` explicitly protects bus/periph/DDR-related clocks after registration.
- Dependencies: Linux clock/of/io headers, DT IDs from `rv1108-cru.h`, Rockchip helpers from `clk.h`, plus reset/restart helpers (`rockchip_register_softrst`, `rockchip_register_restart_notifier`). The driver uses `pll_rk3399` and `pll_rk3036`-style rate macros through the shared framework.
- Integration role: `rv1108_clk_init()` is bound with `CLK_OF_DECLARE`, maps the CRU, initializes the provider with fixed `CLK_NR_CLKS`, registers PLLs and branches, protects critical clocks, registers the ARM clock, installs soft resets and restart notifier, then adds the OF provider.
- Risks: this file carries many subsystem-local “pre” clocks whose naming and parentage are easy to misread; wrong divider or gate choices could affect multiple consumers because later clocks often chain from intermediate `*_pre` nodes. Because critical clocks are protected by name, accidental renames would silently change runtime behavior.
- Study notes: compared with newer files, this one leans more on shared pre-clocks and has more legacy-looking domain partitioning. It is also a good reference for Rockchip MMC clock modeling (`MMC(...)` sample/drive taps) and for explicit critical-clock preservation.
