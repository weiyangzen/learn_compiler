# Research: sources/bpf-next/drivers/clk/qcom/clk-hfpll.c

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-hfpll.c`
- Backend for older integer-mode HFPLLs, handling one-time init, enable/disable sequencing, integer rate selection, and lock validation.
- Core logic lives in `__clk_hfpll_init_once()`, `__clk_hfpll_enable()`, `clk_hfpll_set_rate()`, `clk_hfpll_init()`, and the exported `clk_ops_hfpll`; all behavior is parameterized by `struct hfpll_data`.
- Risks/study notes: `set_rate()` explicitly assumes no active downstream dependency; `init_done` caches programming and will not re-read hardware after firmware changes; lock handling is a busy wait with a long timeout or fixed delay fallback.
