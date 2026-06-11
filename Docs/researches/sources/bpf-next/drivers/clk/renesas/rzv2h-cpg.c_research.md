# Research: sources/bpf-next/drivers/clk/renesas/rzv2h-cpg.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/renesas/rzv2h-cpg.c`
- Purpose: RZ/V2H(P) CPG implementation, extending the newer Renesas style with PLL/PLLDSI programming, dynamic dividers, static muxes, module ON/MON gating, MSTOP reference counting, reset controller support, and PM clock domains.
- Important symbols: `rzv2h_cpg_priv`; PLL search helpers `rzv2h_get_pll_pars()` and `rzv2h_get_pll_divs_pars()`; core clock wrappers `pll_clk`, `ddiv_clk`, `rzv2h_ff_mod_status_clk`, `rzv2h_plldsi_div_clk`; module clock control via `rzv2h_mod_clock_endisable()`; reset operations via `__rzv2h_cpg_assert()`.
- Dependencies/config: Linux CCF, reset controller, PM domains, OF provider API, math helpers (`math64`, `math`, `minmax`), and SoC tables/types from `rzv2h-cpg.h`.
- Integration role: provides the hardware-specific implementation for RZ/V2H-family SoCs, including exported helper symbols for PLL parameter solving in the `"RZV2H_CPG"` namespace.
- Risks: `priv->mstop_count -= 16` intentionally rebases the allocated array so index arithmetic matches register numbering; that is clever but brittle and easy to misuse later. PLLDSI parameter caching is per-instance and shared across determine/set flows; mismatched call sequences could be hard to reason about. `rzv2h_cpg_reset_xlate()` performs linear search over reset descriptors for every translation.
- Study notes: unlike `rzg2l`, module clock IDs are synthesized from ON-register index and bit via `GET_MOD_CLK_ID()`, so array layout is tied directly to hardware bit positions.
