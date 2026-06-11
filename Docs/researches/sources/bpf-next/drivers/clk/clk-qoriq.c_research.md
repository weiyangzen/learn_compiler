# Research: sources/bpf-next/drivers/clk/clk-qoriq.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-qoriq.c`
- Purpose: large SoC-family clockgen initializer for Freescale/NXP QorIQ parts, building PLL/divider/mux clocks plus legacy and modern OF provider interfaces.
- Key symbols/config: `clockgen_chipinfo` tables encode per-compatible topology, register layout, and peripheral hookups; `create_sysclk()`, `create_coreclk()`, `create_plls()`, and `create_muxes()` build the hierarchy; `clockgen_clk_get()` serves phandle requests using `QORIQ_CLK_*` selectors.
- Dependencies/integration/risks: mixes MMIO clockgen registers, optional GUTS/RCW reads, `dt-bindings/clock/fsl,qoriq-clockgen.h`, legacy `CLK_OF_DECLARE()` nodes, and a follow-on `qoriq-cpufreq` platform device; the whole driver is a singleton (`static struct clockgen`) with legacy-init ordering hacks, and cmux filtering depends on a heuristic that treats the current default parent rate as the maximum allowed core rate.
