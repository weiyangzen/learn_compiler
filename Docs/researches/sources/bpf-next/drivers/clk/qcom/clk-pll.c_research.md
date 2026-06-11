# Research: sources/bpf-next/drivers/clk/qcom/clk-pll.c

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-pll.c`
- Generic non-Alpha PLL backend supporting plain PLLs, vote-controlled children, and SR2 variants, plus simple configuration helpers.
- Important symbols are `clk_pll_enable()/disable()/set_rate()/recalc_rate()`, `find_freq()`, `wait_for_pll()`, `clk_pll_vote_ops`, `clk_pll_sr2_ops`, and the configure helpers that optionally enable FSM mode through `common.h`.
- Risks/study notes: table lookup is first-fit on ascending `freq_tbl`; live rate changes fully disable and re-enable the PLL; normal enable uses fixed lock delays while vote/SR2 paths poll status bits.
