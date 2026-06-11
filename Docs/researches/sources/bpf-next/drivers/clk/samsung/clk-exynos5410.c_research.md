# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos5410.c

Source group: `group-001173-67bc924955f3`
Grouped report: `Docs/researches/groups/group-001173-67bc924955f3_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5410.c`
Purpose: compact Exynos5410 clock driver covering a smaller subset of the SoC clock tree: PLLs, CPU/KFC mux/div clocks, FSYS/PERIC clocks, and selected gates.

Important symbols/configuration:
- `exynos5410_mux_clks`, `exynos5410_div_clks`, `exynos5410_gate_clks` define the supported slice of the clock topology.
- `exynos5410_plls` binds six PLLs; only `epll` gets a visible 24 MHz rate table (`exynos5410_pll2550x_24mhz_tbl`).
- `CLKS_NR` is fixed at `512`, unlike the ID-derived sizing used in newer files.
- Parent groups such as `group2_p`, `mpll_bpll_p`, and `sclk_mpll_bpll_p` build MMC/UART/USB source selection.

Dependencies:
- Uses Samsung clock helpers from `clk.h`.
- Consumes clock IDs from `dt-bindings/clock/exynos5410.h`.
- Reads the first DT input clock with `of_clk_get(np, 0)` to decide whether to attach the EPLL rate table.

Integration role:
- `exynos5410_clk_init()` optionally installs the EPLL rate table for a 24 MHz oscillator, registers a single `samsung_cmu_info`, and exposes the provider via `CLK_OF_DECLARE`.
- The implementation is entirely data-driven; there is no explicit MMIO mapping in this visible file because `samsung_cmu_register_one()` handles it.

Risks:
- Coverage is partial by construction; only clocks listed in the tables are modeled.
- Gate parents such as `"aclk200_fsys"` rely on other registered names being present and spelled correctly.
- Using a hardcoded `CLKS_NR` can waste ID space and hides whether the bound matches the actual last ID.

Study notes:
- This file is a simpler reference than Exynos5420/5260 for understanding Samsung CCF table style.
- Compare its minimal init path with `clk-exynos4.c` to see the difference between `samsung_cmu_register_one()` and the more manual `samsung_clk_init()` flow.
