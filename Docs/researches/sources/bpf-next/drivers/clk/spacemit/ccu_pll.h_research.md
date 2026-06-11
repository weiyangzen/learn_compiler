# Research: sources/bpf-next/drivers/clk/spacemit/ccu_pll.h

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spacemit/ccu_pll.h`
Purpose: PLL data structures and declaration macros for both regular PLL and PLLA variants.

Important symbols/configuration: `struct ccu_pll_rate_tbl` captures the register image for one supported rate; comments document the ABI difference between regular PLL and PLLA register layouts; `CCU_PLL_RATE` and `CCU_PLLA_RATE` build entries; `CCU_PLL_DEFINE`/`CCU_PLLA_DEFINE` wrap `CCU_PLL_X_DEFINE` and bind instances to the correct ops table.

Dependencies: Linux CCF and `ccu_common.h`.

Integration role: table-driven declarative interface used by K1/K3 root-clock definitions.

Risks/study notes: only enumerated table entries are valid operating points; the parent for every PLL is defined as `clk_parent_data { .index = 0 }`, so parent resolution is implicit and handled externally by the framework/DT.
