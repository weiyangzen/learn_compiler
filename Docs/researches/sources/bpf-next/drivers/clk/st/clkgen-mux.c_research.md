# Research: sources/bpf-next/drivers/clk/st/clkgen-mux.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/st/clkgen-mux.c`
- Purpose: tiny DT-init driver for ST clockgen mux blocks.
- Important symbols/configuration: `struct clkgen_mux_data`, `stih407_a9_mux_data`, `clkgen_mux_get_parents()`, and `st_of_clkgen_mux_setup()`; muxes are registered with `CLK_SET_RATE_PARENT`.
- Dependencies/integration: uses `clkgen_a9_lock` from `clkgen-pll.c` via `clkgen.h`; registration is via `CLK_OF_DECLARE()` for `st,stih407-clkgen-a9-mux`.
- Risks/study notes: only one hardcoded mux description is visible here, so extensibility is limited; fallback to parent-node `reg` preserves old DT layouts.
