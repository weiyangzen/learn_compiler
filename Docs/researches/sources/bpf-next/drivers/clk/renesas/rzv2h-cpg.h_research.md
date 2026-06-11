# Research: sources/bpf-next/drivers/clk/renesas/rzv2h-cpg.h

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/renesas/rzv2h-cpg.h`
- Purpose: descriptor/header layer for RZ/V2H(P) CPG clocks, muxes, dynamic dividers, module clocks, resets, and PLL description.
- Important symbols: packed configuration structs `pll`, `ddiv`, `smuxed`, `fixed_mod_conf`; builder macros `PLL_PACK_LIMITS`, `DDIV_PACK`, `SMUX_PACK`, `BUS_MSTOP`, `DEF_PLLDSI_DIV`, `DEF_MOD_MUX_EXTERNAL`; descriptor structs `cpg_core_clk`, `rzv2h_mod_clk`, `rzv2h_reset`, `rzv2h_cpg_info`.
- Dependencies/config: Linux bitfield helpers and types; used directly by `rzv2h-cpg.c` and by SoC-specific table files not shown here.
- Integration role: central schema for per-SoC descriptions. It captures monitor-bit presence, no-RMW divider behavior, module PM eligibility, external-clock mux exceptions, and PLLDSI limit pointers.
- Risks: heavy use of packed bitfields in public structs means wrong widths or values can silently truncate. `BUS_MSTOP_NONE` is encoded as all ones, so callers must treat it as sentinel rather than real packed data.
- Study notes: `CSDIV_NO_MON` shows this family distinguishes dynamic dividers with and without monitor support; `FF_MOD_STATUS` clocks are fixed-factor clocks with custom `is_enabled()` semantics backed by module monitor bits.
