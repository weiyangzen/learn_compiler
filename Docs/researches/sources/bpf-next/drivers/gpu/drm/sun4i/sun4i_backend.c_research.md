# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_backend.c

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_backend.c`
- Purpose: Allwinner display backend engine implementation for layer composition, format setup, limited colorspace conversion, frontend interaction, and per-platform quirks.
- Important symbols: `struct sun4i_backend_quirks`, engine ops table `sun4i_backend_engine_ops`, layer update helpers (`*_coord`, `*_formats`, `*_buffer`, `*_zpos`), atomic policy in `sun4i_backend_atomic_check()`, component bind/unbind, and output-mux selection.
- Dependencies: component framework, DRM plane/atomic/DMA helpers, `sunxi_engine` abstraction, optional `sun4i_frontend`, regmap, reset/clk/of_graph.
- Integration role: one pipeline component under the sun4i DRM master. It registers itself in `drv->engine_list`, owns layer programming, and can route one plane through a frontend scaler/colorspace block when required.
- Risks: alpha/pipe assignment logic is hardware-specific and easy to regress; only one YUV plane and one frontend-fed layer are allowed. `sun4i_backend_find_frontend()` appears to `of_node_put(remote)` before comparing `remote == frontend->node`, which is worth careful lifetime review.
- Study notes: the engine composes in two pipes, not a full arbitrary blender, which explains the nontrivial `atomic_check()` constraints on alpha placement and z-order validity.
