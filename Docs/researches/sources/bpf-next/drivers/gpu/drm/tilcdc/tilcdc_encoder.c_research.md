# Research: sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_encoder.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_encoder.c`
- Purpose: bridge attachment layer for tilcdc.
- Important symbols/config: `tilcdc_encoder_create()` discovers a single downstream bridge from OF, allocates a simple encoder, and `tilcdc_attach_bridge()` creates a bridge connector attached to that encoder.
- Dependencies/integration: integrated by `tilcdc_drv.c`; uses `priv->encoder` and `priv->connector` as singleton outputs.
- Risks/study notes: no bridge means probe continues with `0`, but later probe code treats missing connector as `-EPROBE_DEFER`; output routing is fixed to CRTC 0.
