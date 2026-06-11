# Research: sources/bpf-next/drivers/clk/renesas/rzg2l-cpg.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/renesas/rzg2l-cpg.c`
- Purpose: CPG driver for RZ/G2L-family SoCs with richer clock primitives than classic MSSR, including programmable dividers/muxes, PLLs, DSI/PLL5 handling, module ON/MON clocks, MSTOP reference counting, resets, PM domains, and debugfs visibility.
- Important symbols: `rzg2l_cpg_priv`; `clk_hw_data`, `div_hw_data`, `sd_mux_hw_data`; `mod_clock` plus `mstop`; notifier helpers `rzg2l_cpg_sd_clk_mux_notifier()` and `rzg3s_cpg_div_clk_notifier()`; DSI/PLL5 pipeline functions like `rzg2l_cpg_get_foutpostdiv_rate()`, `rzg2l_cpg_dsi_div_set_divider()`, and `rzg2l_cpg_sipll5_set_rate()`.
- Dependencies/config: Linux CCF, reset controller, generic PM domains, debugfs, OF clock provider, SoC-specific `rzg2l_cpg_info` from other files, and clock metadata from `rzg2l-cpg.h`.
- Integration role: this is the family-specific clock provider for newer Renesas parts where module clock enable, MSTOP standby state, and resets are tightly coupled. It also auto-creates an always-on genpd that adds eligible module clocks to device PM.
- Risks: several global statics (`dsi_div_target`, `dsi_div_ab_desired`) make DSI divider state process-global rather than per-device. Shared-MSTOP logic is subtle and depends on registration order/reference counts being correct. Some reset and clock enable paths optimistically write then poll, with rollback only in some cases.
- Study notes: the most nontrivial path is the DSI video clock chain: DSI divider determines target divider, stores mux/div params in `priv`, then parent clocks consume that derived state during their own `determine_rate`/`set_rate`.
