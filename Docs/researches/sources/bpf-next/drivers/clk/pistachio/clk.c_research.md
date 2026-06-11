# Research: sources/bpf-next/drivers/clk/pistachio/clk.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/pistachio/clk.c`
- Purpose: shared provider allocation and simple registration helpers for Pistachio mux/div/gate/fixed-factor clocks.
- Important symbols: `pistachio_clk_alloc_provider()`, `pistachio_clk_register_provider()`, `pistachio_clk_register_gate/mux/div/fixed_factor()`, `pistachio_clk_force_enable()`.
- Dependencies: OF MMIO mapping, CCF registration APIs, dynamic allocation.
- Integration role: infrastructure layer used by all Pistachio init functions to reduce repeated boilerplate.
- Risks: providers intentionally keep mapped base and allocated clock arrays for lifetime; failure paths only free allocations before registration, not after partial clock registration.
- Study notes: helper layer is intentionally thin; it does not abstract PLLs, which are handled separately in `clk-pll.c`.
