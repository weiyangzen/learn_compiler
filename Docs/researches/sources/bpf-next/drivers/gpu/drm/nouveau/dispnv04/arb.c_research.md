# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/arb.c

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/arb.c`
- Purpose: Legacy display FIFO arbitration calculator for NV04/NV10/NV20-class hardware, computing burst size and low-watermark values to avoid scanout “snow.”
- Important symbols/config: Uses `nv_fifo_info` and `nv_sim_state`; core algorithms are `nv04_calc_arb()`, `nv10_calc_arb()`, `nv04_update_arb()`, `nv20_update_arb()`, and public `nouveau_calc_arb()`. Inputs include pixel clock, memory/core clocks, memory width/type, page miss, CAS latency, bpp, and dual-head state.
- Dependencies/integration: Called from CRTC base update code to program arbitration registers; depends on low-level clock queries (`nouveau_hw_get_clock`), PCI IDs, and register reads via `nvif_rd32`.
- Risks/study notes: The math is heavily empirical and hardware-family-specific; comments admit “magic numbers.” Any regression here likely manifests as display corruption under load rather than clean failures.
