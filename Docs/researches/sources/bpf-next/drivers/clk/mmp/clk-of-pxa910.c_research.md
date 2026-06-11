# Research: sources/bpf-next/drivers/clk/mmp/clk-of-pxa910.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-of-pxa910.c`
- Purpose: OF clock init for PXA910 with separate APBC and APBCP buses plus AXI/APMU clocks and reset lines.
- Important symbols: `struct pxa910_clk_unit`; bus-specific tables `apbc_*`, `apbcp_*`, `apmu_*`; staged init mirrors other MMP-family files.
- Dependencies/integration: DT compatible `"marvell,pxa910-clock"`; needs four MMIO regions (`mpmu`, `apmu`, `apbc`, `apbcp`) and helper registration functions from the MMP clock library.
- Risks/study notes: `pxa910_clk_reset_init()` populates APBCP reset cells using `pxa_unit->apbc_base + apbcp_gate_clks[i].offset` instead of `apbcp_base`, which looks like a likely bug in reset register addressing; mapping cleanup on init failure is otherwise explicit.
