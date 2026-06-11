# Research: sources/bpf-next/drivers/clk/pistachio/clk-pistachio.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/pistachio/clk-pistachio.c`
- Purpose: declarative top-level registration of Pistachio core, peripheral, system, and external-gate clock providers.
- Important symbols: `pistachio_gates[]`, `pistachio_divs[]`, `pistachio_muxes[]`, `pistachio_plls[]`, per-provider init functions (`pistachio_clk_init`, `pistachio_clk_periph_init`, `pistachio_cr_periph_init`, `pistachio_cr_top_init`), critical clock arrays.
- Dependencies: helper framework from local `clk.h`/`clk.c`, dt-binding enums from `pistachio-clk.h`, generic mux table registration for `debug_mux`.
- Integration role: maps multiple DT compatibles to separate providers, each with its own clock namespace size and register base, then force-enables critical clocks for CPU/system stability.
- Risks: clock topology is table-driven and string-linked; wrong parent names break registration silently except for `IS_ERR` warnings in provider registration. `debug_mux` uses a sparse table (`mux_debug_idx`) that must stay aligned with the parent list.
- Study notes: this file contains the topology, not the mechanics; most clocks are one-stage or two-stage mux/div/gate constructions rooted in locally declared names.
