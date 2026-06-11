# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_backend.h

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_backend.h`
- Purpose: backend register definitions, constants, state structure, and exported layer-programming helpers.
- Important symbols: register macros `SUN4I_BACKEND_*`, layer/format constants, `SUN4I_BACKEND_NUM_*` limits, `struct sun4i_backend`, and conversion helper `engine_to_sun4i_backend()`.
- Dependencies: clk/reset/regmap/of plus the local `sunxi_engine` abstraction and forward declaration of `sun4i_frontend`.
- Integration role: serves as the programming contract between backend core, layer code, and the CRTC/engine framework.
- Risks: many format and address macros encode hardware bit-level layout directly; callers must supply values already transformed into “bits” vs “bytes” where required.
- Study notes: header makes the hardware shape explicit: 4 layers, 1 frontend-fed layer max, 1 YUV plane max.
