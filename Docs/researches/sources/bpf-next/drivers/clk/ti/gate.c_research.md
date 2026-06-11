# Research: sources/bpf-next/drivers/clk/ti/gate.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/gate.c`
Purpose: standalone and composite gate-clock registration for TI/OMAP hardware. Key pieces are the reusable `omap_gate_clk_ops`, pure-clockdomain `omap_gate_clkdm_clk_ops`, the OMAP36xx HSDIV restore workaround in `omap36xx_gate_clk_enable_with_hsdiv_restore()`, and the family of `CLK_OF_DECLARE()` setup functions for plain, wait, composite, clkdm, HSDIV, and SoC-specific gate types. Integration role: gate nodes create `clk_hw_omap` objects wired to default enable/disable or clockdomain-only behavior; composite gate nodes feed `composite.c`. Dependencies are `clkt_dflt.c`, `clockdomain.c`, `clkt_iclk.c`, and DT register decoding from `clk.c`. Risks/study notes: many compatible variants differ only in `clk_hw_omap_ops`, so using the wrong compatible can subtly break readiness waits; the HSDIV restore path assumes a very specific parent-parent topology.
