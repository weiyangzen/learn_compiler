# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r.c

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-r.c`
- Purpose: PRCM/R-CCU driver for the always-on “R” domain used on A83T/H3/A64 family parts.
- Important symbols/configuration: `ar100_clk` with variable predivider, fixed-factor `ahb0_clk`, `apb0_clk`, reusable `apb0_gate_parent`, generic `ir_clk`, and A83T-specific `a83t_ir_clk` with different parents/prediv.
- Dependencies: sunxi-ng divider/gate/mp/nm/reset helpers and `ccu-sun8i-r.h`.
- Integration role: selects a descriptor by compatible string and registers a small set of always-on peripheral clocks/resets through `devm_sunxi_ccu_probe()`.
- Risks: file mutability assumptions are visible in comments about non-const parent arrays for A83T; variant-specific exported sets differ, so the same declarations are selectively exposed.
- Study notes: much smaller than the main CCUs; focus on the separation between internal bus clocks (`AHB0/APB0`) and exported leaf clocks.
