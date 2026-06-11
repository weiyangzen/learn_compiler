# Research: sources/bpf-next/drivers/clk/versatile/Makefile

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/versatile/Makefile`
Build rules for Versatile/reference-design clock code. `CLK_ICST` pulls in the ICST math core and wrappers, `CONFIG_INTEGRATOR_IMPD1` adds IM-PD1 support, `CLK_SP810` adds SP810 mux clocks, and `CLK_VEXPRESS_OSC` adds the regmap-backed VExpress oscillator driver. Study note: the split between `icst.o`, `clk-icst.o`, and platform binding files matches reusable math vs hardware binding layers.
