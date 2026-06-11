# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_lcdc_encoder.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_lcdc_encoder.c`
- Purpose: MDP4 LCDC/LVDS encoder, including timing programming, LVDS PHY lane mux setup, regulator/clock management, and mode validation.
- Important symbols: `setup_phy()` programs large per-bpp LVDS mux tables and lane enables; `mode_set()` computes LCDC timing registers; `enable()` chooses 18bpp DMA packing/dither defaults, routes to `INTF_LCDC_DTV`, enables regulators/clock, calls `setup_phy()`, then enables LCDC; `mode_valid()` requires exact clock rounding.
- Dependencies/integration: Uses connector display info to infer BPC, `mdp4_get_lcdc_clock()` for PLL-backed clock, bulk regulators, and CRTC routing helpers.
- Risks: PHY setup is heavily hard-coded (`nchan = 1`, `swap = 0`, default 18bpp fallback); enable path logs regulator/clock failures but continues; exact clock matching in `mode_valid()` can reject modes that might otherwise be tolerable.
- Study notes: This is the most board/panel-assumptive MDP4 encoder path in the prompt, and the large LVDS bit-mux tables are the key hardware-specific content.
