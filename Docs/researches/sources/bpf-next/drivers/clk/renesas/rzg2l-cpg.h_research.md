# Research: sources/bpf-next/drivers/clk/renesas/rzg2l-cpg.h

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/renesas/rzg2l-cpg.h`
- Purpose: descriptor header for the RZ/G2L CPG family.
- Important symbols: register/bit macros (`CPG_SIPLL5_*`, `CPG_PL5_SDIV`, `CPG_RST_MON`, `MSTOP(...)`), clock descriptor `struct cpg_core_clk`, module/reset descriptors `struct rzg2l_mod_clk` and `struct rzg2l_reset`, SoC descriptor `struct rzg2l_cpg_info`, and macro builders like `DEF_G3S_DIV`, `DEF_SD_MUX`, `DEF_COUPLED`, `DEF_RST_MON`.
- Dependencies/config: Linux notifier type, generic clock binding IDs such as `MOD_CLK_BASE`, and consumers in `rzg2l-cpg.c`.
- Integration role: encodes the contract for per-SoC tables: core clock kinds, divider encoding, mux tables, invalid/max-rate constraints, MSTOP sharing, coupled module clocks, no-PM module lists, and critical reset lists.
- Risks: many fields have overloaded meaning by `type`; e.g. `conf`/`sconf` packing, `default_rate` vs `max_rate`, and notifier callbacks are only valid for selected clock types. Incorrect table definitions would fail at runtime, not compile time.
- Study notes: `DEF_G3S_DIV` and `DEF_SD_MUX` are where notifier-backed safety rules are injected; `MSTOP(name, bitmask)` packs bus register offset and mask into one `u32`.
