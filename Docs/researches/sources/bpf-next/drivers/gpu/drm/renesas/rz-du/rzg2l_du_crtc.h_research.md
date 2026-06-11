# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_crtc.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_crtc.h`
- Purpose: declares the RZ/G2L CRTC object/state and public helpers.
- Important symbols: `struct rzg2l_du_crtc` with `initialized`, vblank/page-flip fields, VSP attachment, optional source metadata, reset, and three clocks; `struct rzg2l_du_crtc_state` with `outputs`.
- Dependencies/configuration: includes DRM CRTC/writeback headers and VSP1 API types; the struct stores a `vsp_pipe` index for compositor routing.
- Integration role: shared internal contract across driver, KMS, and VSP code.
- Risks: `sources`/`sources_count` are declared here but not used in the visible subset, so their lifecycle is elsewhere.
- Study notes: the design is single-CRTC today (`RZG2L_DU_MAX_CRTCS` in the driver header), but the struct is prepared for routing metadata.
