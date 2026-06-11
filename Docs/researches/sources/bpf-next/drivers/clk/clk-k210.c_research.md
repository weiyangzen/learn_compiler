# Research: sources/bpf-next/drivers/clk/clk-k210.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-k210.c`
- Purpose: full clock tree for Canaan Kendryte K210, covering PLLs, ACLK, mux/divider/gate child clocks, and early PLL1 bring-up.
- Key symbols: `k210_clk_cfgs[]` is the per-clock hardware map; `k210_pll_enable_hw()` contains the PLL0 reparenting sequence to keep CPU/SRAM alive; `k210_register_*()` helpers build the tree; `k210_clk_early_init()` powers PLL1 before normal init.
- Integration: early `CLK_OF_DECLARE` provider backed by `k210_sysclk`, with parent links expressed via `clk_parent_data` and many clocks marked `CLK_IS_CRITICAL`.
- Risks/study notes: `k210_aclk_set_selector()` clears bits with `reg &= K210_ACLK_SEL` instead of `~K210_ACLK_SEL`, which would clobber unrelated selector bits and looks like a bug; failure paths mostly leak partially registered clocks, acceptable for early boot but worth noting.
