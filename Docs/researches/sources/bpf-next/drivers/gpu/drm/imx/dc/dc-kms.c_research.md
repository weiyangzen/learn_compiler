# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-kms.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-kms.c`
- Purpose: KMS assembly for the i.MX8 DC driver.
- Important symbols: `dc_drm_mode_config_funcs`, `dc_kms_init_encoder_per_crtc()`, `dc_kms_init()`, `dc_kms_uninit()`.
- Dependencies: DRM mode config, bridge, bridge connector, simple encoder, poll/vblank helpers, `dc_crtc_init()`.
- Integration role: creates CRTCs, attaches bridges/connectors per output, initializes vblank, and finalizes DRM mode configuration.
- Risks: bridge lookup may validly return `-ENODEV` and skip connector creation; `encoder->possible_crtcs` is a single-bit mask tied to CRTC index.
- Study notes: bridge discovery uses the tcon child node, not the main DC device node.
