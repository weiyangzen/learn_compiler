# Research: sources/bpf-next/drivers/clk/qcom/clk-alpha-pll.c

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-alpha-pll.c`
- Implements the main Qualcomm Alpha PLL backend: per-family register layouts (`clk_alpha_pll_regs`), generic enable/disable/rate math, many family-specific configure/prepare/set_rate paths, post-divider helpers, and exported `clk_ops` tables plus `qcom_clk_alpha_pll_configure()` dispatch.
- Key symbols are `wait_for_pll()`, `alpha_pll_round_rate()`, `clk_alpha_pll_update_latch()`, family-specific helpers like `clk_trion_pll_configure()` / `clk_zonda_pll_set_rate()`, and the many `*_ops` exports. It depends on `regmap`, the common clock framework, and `common.h` helpers such as `qcom_pll_set_fsm_mode()`.
- Risks/study notes: this file is highly variant-driven, so correctness depends on matching `.regs`, `.flags`, and selected ops; `GET_PLL_TYPE()` only makes sense when `.regs` points into `clk_alpha_pll_regs`; several flows intentionally skip reconfiguration if bootloader left PLLs enabled; wait logic is mostly fixed-delay/poll loops; `zonda_pll_adjust_l_val()` has unusual visible arithmetic and is worth double-checking during review.
