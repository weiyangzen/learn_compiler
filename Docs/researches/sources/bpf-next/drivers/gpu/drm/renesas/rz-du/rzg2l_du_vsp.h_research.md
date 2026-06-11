# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_vsp.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_vsp.h`
- Purpose: declares RZ/G2L VSP compositor objects, plane state, and optional stub APIs.
- Important symbols: `struct rzg2l_du_vsp_plane`, `struct rzg2l_du_vsp`, `struct rzg2l_du_vsp_plane_state`, plus `rzg2l_du_vsp_get_drm_plane()`.
- Dependencies/configuration: enabled when `CONFIG_VIDEO_RENESAS_VSP1` is set; otherwise returns `-ENXIO` or no-ops.
- Integration role: shared interface between the KMS/CRTC side and the VSP implementation.
- Risks: unlike the R-Car variant, this state stores only `format`; it assumes memory access via GEM DMA objects and thus has stricter implicit buffer expectations.
- Study notes: compare with `rcar_du_vsp.h` to see what features were intentionally dropped for the RZ/G2L path.
