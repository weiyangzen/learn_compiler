# Research: sources/bpf-next/drivers/clk/clk-hsdk-pll.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-hsdk-pll.c`
- Purpose: Synopsys HSDK PLL driver with table-driven discrete rates for core, general-purpose, and HDMI PLLs.
- Key symbols: `hsdk_pll_cfg` tables encode supported rates and divider fields; `hsdk_pll_recalc_rate()` derives rate from register fields; `hsdk_pll_core_update_rate()` adds the interface-clock divider side effect for high core frequencies.
- Integration: one early `CLK_OF_DECLARE` path for the core PLL and a normal platform driver for GP/HDMI PLLs; uses MMIO resources and OF match data.
- Risks/study notes: only rates present in the static tables are legal; lock handling is a fixed `udelay(100)` plus status check, not a true poll loop.
