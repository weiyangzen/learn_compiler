# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_vsp.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_vsp.c`
- Purpose: integrates the DU with a Renesas VSP1 compositor, exposing VSP-backed DRM planes and driving atomic updates, framebuffer mapping, and vblank/page-flip completion.
- Important symbols: `rcar_du_vsp_complete()` handles VSP completion callbacks; `rcar_du_vsp_enable()/disable()` configure the LIF; `rcar_du_vsp_map_fb()/unmap_fb()` build/map SG tables for imported or contiguous DMA buffers; `rcar_du_vsp_plane_setup()` translates DRM plane state into `vsp1_du_atomic_config`.
- Dependencies/configuration: depends heavily on DRM atomic helpers, GEM DMA helpers, scatterlist/DMA APIs, V4L2 pixel formats via `rcar_du_format_info()`, and VSP1 DU APIs such as `vsp1_du_atomic_update()` and `vsp1_du_map_sg()`.
- Integration role: this is the compositor backend for the R-Car DU pipeline; it sits between DRM planes/CRTCs and the external VSP device, and also feeds writeback setup through `rcar_du_writeback_setup()`.
- Risks: SG-table lifetime is split across prepare/cleanup paths and writeback jobs, so failures must unwind exactly; format handling rewrites alpha-capable fourccs when blending disables per-pixel alpha, which is easy to miss in debugging.
- Study notes: Gen4 adds extra formats only through the format table; the plane state keeps mapped SG tables, so visible/non-visible transitions are important for resource ownership.
