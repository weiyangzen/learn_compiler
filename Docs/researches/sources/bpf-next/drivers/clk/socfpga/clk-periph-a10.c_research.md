# Research: sources/bpf-next/drivers/clk/socfpga/clk-periph-a10.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-periph-a10.c`
Implements Arria10 peripheral/free clocks with simple divider and parent-readback behavior. Important symbols are `clk_periclk_recalc_rate()`, `clk_periclk_get_parent()`, the `CLK_MGR_FREE_*` definitions, and `__socfpga_periph_init()` which parses `reg`, `div-reg`, and `fixed-divider`. It depends on `clk_mgr_a10_base_addr` and standard CCF registration; integration is direct DT node registration. Study note: only a few named clocks use the free-clock parent field, so parent reporting is intentionally narrow.
