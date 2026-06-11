# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_crtc.c

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_crtc.c`
- Purpose: DRM CRTC glue between a `sunxi_engine` backend/frontend stack and the TCON timing controller.
- Important symbols: `struct sun4i_crtc` helper usage, `sun4i_crtc_atomic_*` callbacks, vblank enable/disable, `sun4i_crtc_mode_set_nofb()`, and constructor `sun4i_crtc_init()`.
- Dependencies: DRM atomic/vblank helpers, TCON interface (`sun4i_tcon_*`), `sunxi_engine` ops, OF graph for `crtc.port`.
- Integration role: created per TCON and associated engine; delegates mode programming to both TCON and engine, and bridges DRM event/vblank semantics to TCON interrupts.
- Risks: `sun4i_crtc_atomic_begin()` stores events in `scrtc->event`, but `atomic_flush()` also directly consumes `crtc->state->event`; that split is worth tracing with the rest of the pipeline. Encoder lookup assumes one encoder per TCON in practice.
- Study notes: overlay planes are created by the engine and then patched to point at this CRTC after `drm_crtc_init_with_planes()`.
