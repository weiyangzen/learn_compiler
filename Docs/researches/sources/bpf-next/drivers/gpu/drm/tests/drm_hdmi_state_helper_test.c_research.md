# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_hdmi_state_helper_test.c

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_hdmi_state_helper_test.c`
- Purpose: comprehensive KUnit coverage for HDMI connector state helpers, especially `drm_atomic_helper_connector_hdmi_check()`, reset defaults, mode filtering, TMDS/bpc/format selection, and infoframe programming behavior.
- Important symbols: `drm_atomic_helper_connector_hdmi_priv` is the test harness container; `__connector_hdmi_init()` builds a minimal DRM pipeline with plane/CRTC/encoder/connector; `dummy_connector_get_modes()` injects EDID-backed modes; `test_encoder_atomic_enable()` exercises `drm_atomic_helper_connector_hdmi_update_infoframes()`.
- HDMI behavior knobs: `dummy_connector_hdmi_funcs` accepts infoframes; `reject_connector_hdmi_funcs` and `reject_100mhz_connector_hdmi_funcs` force `.tmds_char_rate_valid()` failures; AVI/HDR/audio rejection helpers validate per-infoframe failure handling.
- Dependencies: core DRM atomic helpers, EDID parsing (`drm_edid_*`), HDMI helper/state helper APIs, KUnit helpers from `drm_kunit_helpers.*`, and canned EDIDs from `drm_kunit_edid.h`.
- Integration role: acts as an executable spec for how connector state fields such as `broadcast_rgb`, `output_bpc`, `output_format`, `tmds_char_rate`, and HDR/audio infoframe state should be derived during atomic check/commit.
- Risks and edge cases covered: repeated `-EDEADLK` retry loops; mode-change triggering on property changes; fallback ordering between RGB/YUV420/YUV422 and 8/10/12 bpc; DVI-vs-HDMI behavior; VIC-1 special casing; infoframe failures only surfacing during commit paths. Study note: this file encodes expected policy decisions more clearly than comments in helper code likely do.
