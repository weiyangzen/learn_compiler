# Research: sources/bpf-next/drivers/clk/sophgo/clk-sg2042-pll.c

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/sophgo/clk-sg2042-pll.c`
Purpose: SG2042 PLL provider implementing MPLL/FPLL/DPLL rate calculation and programming.

Important symbols/configuration: `struct sg2042_pll_clock`; `sg2042_pll_ctrl` holds `fbdiv/postdiv/refdiv`; `sg2042_get_pll_ctl_setting()` brute-forces valid settings subject to REFDIV/FBDIV/VCO/output limits; `sg2042_pll_enable()` polls lock/updating bits and toggles enable bits in `R_PLL_CLKEN_CONTROL`; FPLL and DPLLs are registered read-only while MPLL is writable.

Dependencies/integration: depends on `dt-bindings/clock/sophgo,sg2042-pll.h` and `clk-sg2042.h`; parent clocks are firmware names like `"cgi_main"` and `"cgi_dpll0"`.

Risks: provider allocation again assumes IDs fit in `ARRAY_SIZE(sg2042_pll_clks)` slots; enable path warns but continues on poll failure; `determine_rate` always returns `0` even when no valid rate was found, using `proper_rate = 0` as the signal.

Study notes: this file models PLL math directly from hardware formulas and is independent from the clkgen topology file except for parent naming.
