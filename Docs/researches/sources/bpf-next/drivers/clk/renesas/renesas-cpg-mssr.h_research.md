# Research: sources/bpf-next/drivers/clk/renesas/renesas-cpg-mssr.h

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/renesas/renesas-cpg-mssr.h`
- Purpose: shared data-model header for Renesas CPG/MSSR drivers and SoC tables.
- Important symbols: `struct cpg_core_clk`, `struct mssr_mod_clk`, `struct cpg_mssr_pub`, `struct cpg_mssr_info`; helper macros such as `DEF_FIXED`, `DEF_DIV6P1`, `DEF_MOD`, `DEF_MOD_STB`; packing macros `MOD_CLK_PACK` and `MOD_CLK_PACK_10`.
- Dependencies/config: depends on Linux notifier types and on `MOD_CLK_BASE`/clock cell conventions from Renesas clock bindings included indirectly by users.
- Integration role: ABI between generic code in `renesas-cpg-mssr.c` and per-SoC clock tables. The header defines how SoC files describe early clocks, exported core clocks, module clocks, critical clocks, PM clocks, and custom registration callbacks.
- Risks: packed-ID macros are easy to misuse; the same `id` namespace mixes raw core IDs with packed module IDs offset by `MOD_CLK_BASE`. Header formatting suggests some comments were reindented oddly, but semantics are clear.
- Study notes: `reg_layout` is the key switch controlling most backend behavior; understanding `num_total_core_clks` vs `num_core_clks` vs `last_dt_core_clk` is necessary to read registration code.
