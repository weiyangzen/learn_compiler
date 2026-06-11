# Research: sources/bpf-next/drivers/clk/clk-axm5516.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/clk-axm5516.c`
- Purpose: Axxia AXM5516 clock provider implementing read-only PLL clocks, read-only dividers, and read-only muxes over a regmap-backed register space.
- Important symbols/configuration: common `struct axxia_clk`, specialized `axxia_pllclk`, `axxia_divclk`, `axxia_clkmux`, static clock instances with embedded `clk_init_data`, lookup table `axmclk_clocks[]`, and probe path that assigns a shared regmap then registers every clock.
- Dependencies: platform driver core, regmap MMIO backend, CCF, DT binding IDs from `lsi,axm5516-clks.h`.
- Integration role: exports a fixed set of named clocks via `devm_of_clk_add_hw_provider()` and `of_clk_axmclk_get()`, keyed by binding indices.
- Risks: no setters are implemented, so these are observational clocks only; parent arrays for some muxes intentionally duplicate divided parents to represent hardware encoding; all clock objects are static globals, so the driver assumes a single instance.
- Study notes: this file is structurally simple. The most relevant detail is that embedded `clk_init_data` lives in static initializers, unlike many drivers that build init data dynamically at probe time.
