# Research: sources/bpf-next/drivers/clk/clk-milbeaut.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-milbeaut.c`
- Purpose: Socionext Milbeaut M10V CCU driver split between early fixed clock registration and later platform-driver completion of programmable dividers/muxes.
- Key symbols: fixed-factor PLL tables (`m10v_pll_fixed_data`), programmable divider/mux factor tables, custom `m10v_clk_divider_ops` with write-enable semantics and optional stabilization polling, early `m10v_cc_init()` provider bootstrap.
- Integration: global `m10v_clk_data` is seeded early with `-EPROBE_DEFER`; platform probe later fills the rest from MMIO and DT parent name.
- Risks/study notes: the driver is singleton-oriented because `m10v_clk_data` is global; `m10v_clk_divider_set_rate()` logs stabilization timeouts but still returns success.
