# Research: sources/bpf-next/drivers/clk/x86/clk-cgu-pll.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/x86/clk-cgu-pll.c`
Implements Lightning Mountain PLL clocks. `lgm_pll_calc_rate()` computes `(prate * mult + prate * frac / 2^24) / div`; `lgm_pll_recalc_rate()` extracts multiplier/divider/fraction from two PLL registers, with `TYPE_LJPLL` applying an extra `div *= 4`. Enable/disable toggles bit 0 and polls for lock with `regmap_read_poll_timeout_atomic()`, while registration is descriptor-driven via `lgm_clk_register_plls()`. Risks/study notes: the same status bit is used for enable and readiness, no rate-setting path is provided, and the code treats the regmap pointer as `membase`.
