# Research: sources/bpf-next/drivers/clk/bcm/clk-iproc-armpll.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-iproc-armpll.c`
Purpose: shared Broadcom iProc ARM PLL rate reader/registrar, used by multiple SoCs through `iproc_armpll_setup()`. Important symbols: register definitions for policy/FID/PLLARM blocks, `struct iproc_arm_pll`, helper functions `__get_fid()`, `__get_mdiv()`, `__get_ndiv()`, and `iproc_arm_pll_recalc_rate()`. Dependencies: OF iomap/provider APIs, parent clock name lookup, and SoC DT nodes that expose the expected register layout. Integration/risk/study notes: this helper is read-only from the clock framework’s perspective; it infers the active rate from policy override state, PLL lock status, integer/fractional N divider, and post-divider source selection, so it is tightly coupled to firmware/hardware policy registers.
