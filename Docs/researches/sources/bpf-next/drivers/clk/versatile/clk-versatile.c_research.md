# Research: sources/bpf-next/drivers/clk/versatile/clk-versatile.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/versatile/clk-versatile.c`
Early-init clock glue for Integrator and Versatile core-module auxiliary oscillators. It caches a shared `cm_base` mapping from the parent node, then `cm_osc_setup()` registers an ICST clock using either `cm_auxosc_desc` or `versatile_auxosc_desc`. Dependencies are ICST helper registration and `CLK_OF_DECLARE` compatibles. Study note: this file is intentionally thin; most hardware behavior is inherited from `clk-icst.c`.
