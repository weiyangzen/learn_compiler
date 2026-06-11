# Research: sources/bpf-next/drivers/clk/imx/clk-composite-8m.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-composite-8m.c`
Purpose: i.MX8M composite clock implementation with custom two-stage divider math, mux double-write behavior, and M-core-aware gate handling. Main API is `__imx8m_clk_hw_composite()`.
Dependencies/integration: builds mux/divider/gate sub-clocks on one register using `imx_ccm_lock`, exported to SoC-specific i.MX8M drivers outside this prompt. `composite_flags` selects core/bus/general semantics.
Risks/study notes: `imx8m_clk_composite_compute_dividers()` brute-forces pre/post dividers and may return closest rather than exact rates. The mux write-twice behavior is hardware-specific and important; removing it would risk mismatched SEL_A/B state.
