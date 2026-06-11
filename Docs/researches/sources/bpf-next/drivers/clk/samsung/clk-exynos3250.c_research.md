# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos3250.c

Source group: `group-001172-63028182881f`
Grouped report: `Docs/researches/groups/group-001172-63028182881f_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos3250.c`
Purpose: Common Clock Framework support for Exynos3250, split into three logical providers: the main CMU, a DMC CMU, and an ISP CMU. Compared with the Exynos2200 file, this one mixes declarative clock tables with a small amount of SoC-specific CPU/power-control code.

Important symbols/configuration:
- Register-offset macros define the main CMU, DMC, and ISP register blocks.
- Main CMU clock graph is built from `fixed_factor_clks`, `mux_clks`, `div_clks`, `gate_clks`, `exynos3250_plls`, and `exynos3250_cpu_clks`.
- PLL rate tables (`exynos3250_pll_rates`, `exynos3250_epll_rates`, `exynos3250_vpll_rates`) are ABI-relevant: they encode supported frequencies and divider values for APLL/MPLL/UPLL/BPLL/EPLL/VPLL.
- `E3250_CPU_DIV0`, `E3250_CPU_DIV1`, and `e3250_armclk_d[]` define CPU clock-divider programming for dynamic ARM clock scaling.
- `exynos3_core_down_clock()` directly writes `PWR_CTRL1/2` to enable idle-time clock downscaling.

Dependencies and integration role:
- Depends on Samsung shared clock helpers in `clk.h`, CPU-clock support in `clk-cpu.h`, PLL support in `clk-pll.h`, and Exynos3250 dt-binding IDs.
- Main CMU and DMC CMU are early-registered with `CLK_OF_DECLARE`; ISP is registered later via a dedicated `platform_driver`.
- Main CMU exports the bulk of SoC clocks, DMC adds memory-domain PLL/divider clocks, and ISP adds a smaller island of dividers/gates that depend on main-domain parents such as `mout_aclk_266_sub`.

Visible risks:
- The comment says the main register table includes `APLL_CON0`, but `exynos3250_cmu_clk_regs[]` lists `APLL_LOCK` and omits `APLL_CON0`; if the clock core expects all touched registers in the save/restore list, this may be a suspend/resume gap.
- The ISP “GATE_IP_ISP1” entries are declared against `GATE_IP_ISP0` rather than `GATE_IP_ISP1`; that looks like a concrete copy/paste bug in the visible code.
- `fin_pll` is hardwired to `xusbxti` via a documented hack, so board-specific PLL input detection is intentionally bypassed.
- Many clocks are marked `CLK_IGNORE_UNUSED`; that avoids accidental disablement but can hide missing consumer declarations.

Study notes:
- This driver follows the older Exynos style: one large main clock tree plus smaller domain-specific providers, all manually described in sorted register order to match the manual.
- The main CMU uses layered mux/divider chains heavily: parent selection (`SRC_*`), rate shaping (`DIV_*`), then exposure/control through `GATE_SCLK_*` and `GATE_IP_*`.
- CPU clock handling is a notable difference from the newer arm64 file: `CPU_CLK(...)` plus `exynos3_core_down_clock()` couples clock registration with low-power policy programming.
- For review, prioritize: PLL table correctness, parent-chain names, gate register selection, and consistency between clock IDs, save/restore register lists, and comments.
