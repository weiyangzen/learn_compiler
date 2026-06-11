# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_csc.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_csc.c`
Purpose: color-space-conversion programming for sun8i layers, selecting YUV->RGB or YVU->RGB coefficient tables based on framebuffer format, color encoding, and color range. Important symbols are the `yuv2rgb`/`yuv2rgb_de3` coefficient tables, `sun8i_csc_get_mode()`, `sun8i_csc_setup()`, and `sun8i_de3_ccsc_setup()`.
Dependencies/integration: called from layer code through `sun8i_csc_config()` and depends on mixer generation/layout details from `sun8i_mixer.h`. Risks/study notes: coefficients are static tables with different hardware encodings for DE2 vs DE3; YVU formats are handled by swapping coefficient write positions rather than separate tables.
