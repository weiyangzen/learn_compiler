# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_kms.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_kms.c`
- Purpose: sets up RZ/G2L DRM mode configuration, framebuffer validation, format lookup, VSP discovery from DT, encoder creation, and final CRTC/encoder routing.
- Important symbols: `rzg2l_du_format_infos[]` maps DRM fourcc to V4L2/VSP-friendly metadata; `rzg2l_du_fb_create()` enforces supported formats and max pitch; `rzg2l_du_vsps_init()` parses `renesas,vsps`; `rzg2l_du_modeset_init()` assembles the display pipeline.
- Dependencies/configuration: depends on DRM mode config/gem framebuffer helpers, DT graph parsing, VSP1 topology from the `renesas,vsps` property, and encoder/VSP helpers.
- Integration role: this is the assembly layer that ties SoC routing info, VSP instances, CRTCs, and downstream encoders into a usable DRM device.
- Risks: `cells = ret / rcdu->num_crtcs - 1` assumes a very specific `renesas,vsps` property layout; malformed DT input quickly becomes `-EINVAL`.
- Study notes: format metadata here is shared with the VSP code and is the authoritative format policy for the RZ/G2L DU subset.
