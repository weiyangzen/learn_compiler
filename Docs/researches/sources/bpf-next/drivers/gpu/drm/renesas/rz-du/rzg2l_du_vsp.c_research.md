# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_vsp.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_vsp.c`
- Purpose: VSP-backed compositor implementation for RZ/G2L, exposing DRM planes, formatting plane state into VSP atomic updates, and reporting completion/vblank to the CRTC.
- Important symbols: `rzg2l_du_vsp_complete()`, `rzg2l_du_vsp_enable()/disable()`, `rzg2l_du_vsp_get_drm_plane()`, `__rzg2l_du_vsp_plane_atomic_check()`, and `rzg2l_du_vsp_plane_setup()`.
- Dependencies/configuration: uses DRM plane helpers, GEM DMA objects, VSP1 DU APIs, and format metadata from `rzg2l_du_kms.c`.
- Integration role: analogous to the R-Car VSP path but simpler: it uses direct DMA addresses from GEM DMA objects and does not manage imported SG mappings or writeback.
- Risks: plane removal path derives the VSP pipe from `old_state->crtc`; incorrect state transitions could misroute disable calls if old state were inconsistent.
- Study notes: only two planes are allocated here, with primary/overlay type decided by number of CRTCs; the implementation assumes VSP1-backed DMA-contiguous buffers.
