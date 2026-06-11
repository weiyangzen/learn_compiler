# Research: sources/bpf-next/drivers/clk/mmp/clk-pxa1908-mpmu.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-pxa1908-mpmu.c`
- Purpose: platform driver for PXA1908 MPMU root clocks, registering fixed rates, fixed factors, and `uart_pll`.
- Important symbols: root rates expressed with `HZ_PER_MHZ`; `fixed_factor_clks[]` builds the PLL1 derivative namespace used by APBC/APMU drivers.
- Dependencies/integration: DT compatible `"marvell,pxa1908-mpmu"`; consumers in the APBC/APBCP/APMU drivers rely on the exact parent clock names from this file.
- Risks/study notes: `uart_pll` is only name-registered, not stored in the onecell table; this driver is foundational for the other PXA1908 split controllers.
