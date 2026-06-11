# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra124.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra124.c`
- Purpose: full Tegra124/Tegra132 CAR clock driver, assembling reusable clock components into SoC-specific registration and boot configuration.
- Important symbols/configuration: CAR/PMC register offsets, many PLL parameter/frequency tables (`pll_x`, `pll_c`, `pll_c2`, `pll_c3`, `pll_c4`, `pll_m`, `pll_e`, `pll_re`, `pll_p`, `pll_a`, `pll_d`, `pll_d2`, `pll_dp`, `pll_u`), `tegra124_clks[]` DT/presence table, `devclks[]`, common and SoC-specific init tables, and small extra periph descriptors for `sor0`/`sor0_out`.
- Integration flow: `tegra124_132_clock_init_pre()` maps CAR/PMC, allocates clock storage, initializes oscillator, fixed clocks, PLLs, periphs, and audio clocks. `tegra124_132_clock_init_post()` adds super clocks, resets, EMC clock/provider, devclks, and CPU CAR ops. `tegra124_clock_init()` and `tegra132_clock_init()` differ mainly in init table selection and disabling CPU-cluster clocks on Tegra132.
- Dependencies: reuses common helper files in this subset (`clk-tegra-fixed.c`, `clk-tegra-periph.c`, `clk-tegra-audio.c`, `clk-tegra-super-gen4.c`, `clk-tegra124-emc.c`) plus `clk.h` helpers and DT binding enums.
- Risks: Tegra124 and Tegra132 share the same file but diverge in clock presence and init policy; the custom OF provider defers `TEGRA124_CLK_EMC` until EMC callbacks are available; direct hardware writes enforce PLLD as DSI source for both DSIA/DSIB.
- Study notes: this is the main orchestration file for T124/T132. Read it alongside `clk-tegra124-emc.c` and `clk-tegra-periph.c` to understand how reusable building blocks become a SoC clock tree.
