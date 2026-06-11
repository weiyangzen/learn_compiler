# Research: sources/bpf-next/drivers/clk/ingenic/jz4760-cgu.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/jz4760-cgu.c`
- JZ4760 descriptor file with two PLLs, a custom `jz4760_cgu_calc_m_n_od()` routine, many mux/div/gate combinations for USB/GPU/LCD/GPS/PCM/MMC/SSI, and aliases JZ4760B to the same init function.
- Integration note: this is the first visibly richer dual-PLL topology in the subset; risks/study points are the explicit `TODO` that PLL1 can depend on PLL0 but is not modeled, the reused static parent tables with sparse `-1` slots, and the comment that JZ4760B differences are known but not implemented.
