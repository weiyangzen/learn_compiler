# Research: sources/bpf-next/drivers/clk/socfpga/clk-pll.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-pll.c`
Implements older SoCFPGA PLL clocks created from DT nodes. Important logic is `clk_pll_recalc_rate()` with global bypass handling via `CLKMGR_BYPASS`, `clk_pll_get_parent()`, and `__socfpga_pll_init()` which locates `"altr,clk-mgr"`, maps it, and registers a provider-backed `clk_hw`. It integrates with the legacy SoCFPGA gate/peripheral code through the shared global `clk_mgr_base_addr`. Main risks are the coarse bypass check hardwired to `MAINPLL_BYPASS`, repeated global mapping during init, and implicit cross-file state coupling.
