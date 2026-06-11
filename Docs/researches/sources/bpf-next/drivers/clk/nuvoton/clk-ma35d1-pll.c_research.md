# Research: sources/bpf-next/drivers/clk/nuvoton/clk-ma35d1-pll.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/nuvoton/clk-ma35d1-pll.c`
- Purpose: MA35D1 PLL implementation covering one SMIC-style PLL (`CAPLL`) and several multi-register PLLs with integer, fractional, or spread-spectrum modes.
- Important symbols: frequency limits (`PLL_FREF_*`, `PLL_FCLK_*`), register field macros, `struct ma35d1_clk_pll`, rate calculators, brute-force search `ma35d1_pll_find_closest()`, exported `ma35d1_reg_clk_pll()`.
- Dependencies: bitfield helpers, 64-bit math, DT clock IDs from `dt-bindings`, devm CCF registration.
- Integration role: supplies PLL clock HWs to the main MA35D1 controller; `CAPLL` and `DDRPLL` are exposed with fixed-rate ops, others support runtime reprogramming and prepare/unprepare.
- Risks: `ma35d1_clk_pll_determine_rate()` computes closest settings but then overwrites `req->rate` with current hardware rate, not the found closest candidate; this looks like a likely behavioral bug for rate negotiation. Brute-force search is O(INDIV * FBDIV * OUTDIV) and can be expensive, especially in fractional mode.
- Study notes: driver separates “find settings” from “compute current rate”; `PLL_CTL1_PD` is treated as power-down, with `prepare()` clearing it and `set_rate()` writing registers while still marking PD in `reg_ctl[1]` before later prepare.
