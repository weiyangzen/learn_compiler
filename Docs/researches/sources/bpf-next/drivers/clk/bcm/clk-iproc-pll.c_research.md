# Research: sources/bpf-next/drivers/clk/bcm/clk-iproc-pll.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-iproc-pll.c`
- Purpose: generic Broadcom iProc PLL/leaf-clock implementation for Common Clock Framework (CCF), handling PLL power/reset, VCO/NDIV/PDIV programming, rate calculation, and DT registration of one PLL root plus derived channel clocks.
- Important symbols/configuration: `struct iproc_pll`, `struct iproc_clk`, `pll_calc_param()`, `pll_set_rate()`, `iproc_pll_recalc_rate()`, `iproc_clk_set_rate()`, `iproc_pll_clk_setup()`. Flag-driven behavior comes from `iproc_pll_ctrl`/`iproc_clk_ctrl` and `IPROC_CLK_*` bits in the header. `kp_table`/`ref_freq_table` encode digital filter tuning by reference/VCO band.
- Dependencies: Linux CCF (`clk_hw`, `clk_ops`, providers), MMIO (`readl/writel`), DT helpers (`of_iomap`, `clock-output-names`), and control-layout metadata from `clk-iproc.h`.
- Integration role: reusable backend consumed by SoC-specific descriptor files like `clk-ns2.c`, `clk-nsp.c`, and `clk-sr.c`; those files provide register maps while this file provides the operational logic.
- Risks: heavy dependence on correct bitfield metadata; `bit_mask(width)`-based masking assumes sane widths; fractional-only fast path only checks lock + `ndiv_int` + `pdiv`; lock polling is fixed-delay (`LOCK_DELAY`); setup error path unregisters clocks/maps manually and is sensitive to probe ordering.
- Study notes: read this together with `clk-iproc.h` first; focus on the two layers separately: PLL root ops vs leaf MDIV ops. The most important control flow is `iproc_pll_set_rate()` -> `pll_set_rate()` -> reset/user-mode/VCO/NDIV/PDIV programming -> lock wait.
