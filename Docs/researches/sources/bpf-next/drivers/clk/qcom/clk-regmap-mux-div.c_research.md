# Research: sources/bpf-next/drivers/clk/qcom/clk-regmap-mux-div.c

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-mux-div.c`
- Implements a combined source mux plus half-integer divider block with RCGR-style update handshakes.
- Important symbols are `mux_div_set_src_div()`, `mux_div_determine_rate()`, `__mux_div_set_rate_and_parent()`, and exported `clk_regmap_mux_div_ops`; the algorithm searches parents and divisors to find the best achievable rate.
- Risks/study notes: software caches `src`/`div` after successful programming but does not resync if firmware changes hardware later; dirty-config detection only logs; rate search is brute-force and assumes the half-divider encoding matches `2/(div+1)` math.
