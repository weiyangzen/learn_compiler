# Research: sources/bpf-next/drivers/clk/versatile/Kconfig

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/versatile/Kconfig`
Configuration menu for ARM reference-design clock drivers. `CLK_ICST`, `CLK_SP810`, and `CLK_VEXPRESS_OSC` gate the ICST VCO wrapper, SP810 timer clock muxes, and VExpress oscillator driver respectively, with architecture-oriented defaults and `REGMAP_MMIO`/`VEXPRESS_CONFIG` selects where needed. Integration note: this menu is platform-specific rather than generic common-clk infrastructure.
