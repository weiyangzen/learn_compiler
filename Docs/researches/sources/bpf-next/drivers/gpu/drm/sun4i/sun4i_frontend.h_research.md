# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_frontend.h

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_frontend.h`
- Purpose: frontend register map, data structures, and exported helper declarations.
- Important symbols: `SUN4I_FRONTEND_*` register macros, tiled stride macro `SUN4I_FRONTEND_LINESTRD_TILED`, `struct sun4i_frontend_data`, `struct sun4i_frontend`, exported matcher `sun4i_frontend_of_table`, and update/init helpers.
- Dependencies: list/device/reset/clk/regmap and DRM plane types in consumers.
- Integration role: shared contract for frontend core users, especially backend code deciding whether to offload a plane to the frontend.
- Risks: input/output format macros encode hardware-specific semantic values; mismatches between format helper logic in `.c` and these constants would be silent register programming bugs.
- Study notes: header makes the feature boundary clear: frontend can manipulate format, tiling, CSC, and scaling before backend composition.
