# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_encoder.h

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_encoder.h`
- Purpose: minimal encoder wrapper tying a DRM encoder to an `enum rcar_du_output`.
- Important symbols/configuration: `struct rcar_du_encoder { base, output }` plus `to_rcar_encoder()` and init prototype.
- Dependencies/integration: used by KMS init and CRTC atomic-check routing collection.
- Risks: none beyond the output enum needing to stay consistent with routing tables.
- Study notes: small but important because the CRTC code recovers the logical output from this wrapper.
