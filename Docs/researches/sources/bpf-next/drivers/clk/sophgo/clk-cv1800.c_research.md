# Research: sources/bpf-next/drivers/clk/sophgo/clk-cv1800.c

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/sophgo/clk-cv1800.c`
Purpose: top-level CV1800/CV1810/SG2000 clock-controller driver plus the static definition of the full CV18xx clock tree.

Important symbols/configuration: macro-instantiated PLLs, muxes, bypass dividers, gates, MMUX CPU clocks, and `clk_hw_onecell_data` tables (`cv1800_hw_clks`, `cv1810_hw_clks`); `cv18xx_clk_disable_auto_pd()` clears auto power-down on selected PLL outputs; SoC-specific `pre_init` hooks adjust unsupported/unsafe clocks (`cv1800_pre_init()` disables `clk_disp_src_vip`; `cv18xx_clk_disable_a53()` forces A53-related bypass bits).

Dependencies/integration: depends on register definitions in `clk-cv1800.h`, common clock primitives in `clk-cv18xx-common.h`, IP clock ops/macros in `clk-cv18xx-ip.h`, and PLL ops/macros in `clk-cv18xx-pll.h`; integrates as a `platform_driver` with several `compatible` strings and publishes onecell providers.

Risks: almost all behavior is static-data driven, so wrong register/bit metadata propagates widely; multiple clocks intentionally share gates or parents, which makes independence hardware-dependent; registration stops on first `devm_clk_hw_register()` failure, so one bad clock prevents provider creation; pre-init writes hardware state before registration.

Study notes: this file is the authoritative clock tree description. Separate mental layers: PLL roots, fabric/system clocks, peripheral gates, then per-SoC exported index tables.
