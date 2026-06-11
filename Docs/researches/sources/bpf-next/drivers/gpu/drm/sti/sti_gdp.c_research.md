# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_gdp.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_gdp.c`
Implements GDP graphics planes with double-buffered DMA command nodes. Key hardware abstraction: `struct sti_gdp_node` mirrors the register layout, while `node_list[2]` provides alternating top/bottom node banks. `sti_gdp_atomic_check()` validates supported fourccs, DMA backing, and optionally sets GDP pixel clock parent/rate per mixer; `sti_gdp_atomic_update()` builds a fresh node pair from plane state, crops/clamps instead of scaling, wires next-node chaining via `GAM_GDP_NVN`, and handles progressive vs interlaced posting strategy. `sti_gdp_field_cb()` finalizes deferred disables on VTG field events. Dependencies: DRM DMA fb helpers, VTG, compositor VTG ownership, per-plane clocks on STiH407. Risks: no scaling support despite DRM plane sizing; node DMA allocation/alignment failures leave partial init state; node switching relies on current `NVN` register contents being sane.
