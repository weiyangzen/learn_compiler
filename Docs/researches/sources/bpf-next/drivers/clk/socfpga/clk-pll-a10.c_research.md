# Research: sources/bpf-next/drivers/clk/socfpga/clk-pll-a10.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-pll-a10.c`
Implements Arria10/N5X-era PLL clocks instantiated from DT nodes. Important parts are `clk_pll_recalc_rate()` using `DIVF/DIVQ` from `reg+0x4`, `clk_pll_get_parent()`, global `clk_mgr_a10_base_addr` setup by locating `"altr,clk-mgr"`, and `socfpga_a10_pll_init()`. It integrates as the source of the A10 base address later reused by gate/peripheral init code. Risks are repeated `of_iomap()` of the manager node per clock init path and the use of a global base pointer shared implicitly across multiple files.
