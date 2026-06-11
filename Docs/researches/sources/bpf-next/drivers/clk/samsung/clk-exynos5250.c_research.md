# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos5250.c

Source group: `group-001173-67bc924955f3`
Grouped report: `Docs/researches/groups/group-001173-67bc924955f3_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos5250.c`
Purpose: top-level clock driver for Exynos5250, including PLLs, top/peripheral/media clocks, CPU clock tables, suspend support, and DISP sub-CMU handoff.

Important symbols/configuration:
- Large register-offset block covers CPU, TOP, FSYS, DISP, CDREX, ACP, and ISP gates.
- `exynos5250_clk_regs` enumerates registers saved over suspend.
- `exynos5250_plls` binds seven PLLs to implementations; `*_24mhz_tbl` populate rate tables when `fin_pll` or `mout_vpllsrc` is 24 MHz.
- `exynos5250_mux_clks`, `exynos5250_div_clks`, `exynos5250_gate_clks` define the main tree.
- `exynos5250_disp_subcmu` plus `exynos5250_subcmus[]` define the only subdomain CMU in this file.

Dependencies:
- Uses `clk.h`, `clk-cpu.h`, and `clk-exynos5-subcmu.h`.
- Consumes clock IDs from `dt-bindings/clock/exynos5250.h`.
- Uses OF mapping and the Samsung CCF helpers.

Integration role:
- `exynos5250_clk_init()` maps the CMU, registers fixed external input `fin_pll`, adds a pre-PLL mux for `mout_vpllsrc`, conditionally attaches PLL rate tables, registers all clock classes, programs `PWR_CTRL1/2` idle behavior, installs sleep save/restore, initializes sub-CMUs, and publishes the provider.
- `CLK_OF_DECLARE_DRIVER` makes this an early boot clock source.
- DISP clocks under a power domain are delegated to the generic Exynos5 sub-CMU framework.

Risks:
- Many downstream gates depend on string parents such as `"mout_aclk266_gscl_sub"` or `"div_aclk66"`; registration order matters.
- `PWR_CTRL1/2` are written unconditionally from the clock driver, so bootloader-programmed policy is overwritten.
- PLL rate tables are conditional on exact parent rates; mismatched board oscillators reduce explicit rate coverage.

Study notes:
- The file is mostly data tables; the real control flow is concentrated in `exynos5250_clk_init()`.
- Compare its sub-CMU setup with `clk-exynos5-subcmu.c` to understand how domain clocks are split out.
