# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_kunit_edid.h

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_kunit_edid.h`
- Purpose: static EDID fixtures for DRM KUnit tests, with embedded `edid-decode` annotations documenting intended capabilities and deliberate invalid cases.
- Important symbols: arrays such as `test_edid_dvi_1080p`, `test_edid_hdmi_1080p_rgb_max_100mhz`, `..._max_200mhz`, `..._hdr`, `..._rgb_yuv_dc_max_200mhz`, `..._4k_yuv420_dc_max_200mhz`, and `..._4k_rgb_yuv420_dc_max_340mhz`.
- Configuration encoded in data: HDMI vs DVI identity, max TMDS clock, deep-color support, YCbCr 4:2:0 capability, HDR static metadata blocks, and preferred/native modes.
- Dependencies: consumed by HDMI/helper tests through `drm_edid_alloc()`, `drm_edid_connector_update()`, and mode filtering logic.
- Integration role: gives deterministic mode lists and display capabilities without external hardware; the broken 100 MHz EDID explicitly tests rejection paths against inconsistent source data.
- Risks/study notes: tests rely on byte-accurate EDID semantics, so modifying arrays can silently invalidate multiple expectations; the comments are effectively the source-of-truth mapping between raw bytes and what helper code is expected to infer.
