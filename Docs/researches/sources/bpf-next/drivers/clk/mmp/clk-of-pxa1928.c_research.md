# Research: sources/bpf-next/drivers/clk/mmp/clk-of-pxa1928.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-of-pxa1928.c`
- Purpose: splits PXA1928 clock registration across separate MPMU, APMU, and APBC OF nodes instead of one monolithic controller.
- Important symbols: `APBC_NR_CLKS`, `APMU_NR_CLKS`; `pxa1928_pll_init()`, `pxa1928_apb_periph_clk_init()`, `pxa1928_axi_periph_clk_init()`, and dedicated init entrypoints `pxa1928_mpmu_clk_init()`, `pxa1928_apmu_clk_init()`, `pxa1928_apbc_clk_init()`.
- Dependencies/integration: compatibles `"marvell,pxa1928-mpmu"`, `"marvell,pxa1928-apmu"`, `"marvell,pxa1928-apbc"`; APBC/APMU nodes expect root/intermediate clocks registered by the MPMU node to already exist by name.
- Risks/study notes: `uart_pll` is registered but not inserted into the local `clk_table`; APBC register offsets are derived directly from dt-binding enum values times 4, so ABI depends on stable binding numbering.
