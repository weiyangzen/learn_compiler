# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_audio.c

Source group: `group-001647-b91224bedd7e`
Grouped report: `Docs/researches/groups/group-001647-b91224bedd7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_audio.c`
- Purpose: platform-specific HDMI/DP audio support for i915 display. It computes audio mode data, programs MMIO audio registers during modesets, exposes state to the HDA component/LPE bridge, and enforces CDCLK/power constraints needed for audio playback.
- Important symbols/configuration: `intel_audio_funcs` selects per-generation hooks (`g4x_audio_funcs`, `ibx_audio_funcs`, `hsw_audio_funcs`); HDMI clock/N tables (`hdmi_audio_clock`, `hdmi_aud_ncts_*bpp`) drive `audio_config_hdmi_pixel_clock()` and `audio_config_hdmi_get_n()`; public entry points are `intel_audio_compute_config()`, `intel_audio_codec_enable()`, `intel_audio_codec_disable()`, `intel_audio_codec_get_config()`, `intel_audio_min_cdclk()`, and component lifecycle helpers.
- Dependencies: heavy use of `intel_de_read/write/rmw()` MMIO helpers, DRM ELD helpers (`drm_eld_size()`, `drm_av_sync_delay()`), atomic/CDCLK code, display WA checks, `i915_audio_component` callbacks, and `intel_lpe_audio_*()` for alternate audio path. Synchronization is via `display->audio.mutex`, connector `eld_mutex`, and atomic modeset locks.
- Integration role: called from display modeset sequencing after link training for enable and before pipe/port shutdown for disable. It mirrors ELD into `display->audio.state[]`, notifies external audio drivers through `pin_eld_notify`, updates HDMI sample-rate-derived N programming, and binds to Linux component framework as `I915_COMPONENT_AUDIO`.
- Risks: a lot of behavior is generation- and transport-specific; wrong transcoder/port matching in `find_audio_state()` or stale `encoder->base.crtc` use can misroute updates; fallback HDMI clock programming can hide unsupported clocks; audio power refcount and GLK forced-CDCLK paths are stateful and easy to imbalance; DSC audio workaround math is sensitive to mode/link parameters and guarded only by runtime warnings.
- Study notes: trace call chains around `display->funcs.audio`, `intel_audio_component_ops`, and `intel_audio_min_cdclk()` together; the important split is legacy G4x ELD buffer programming vs. IBX/HSW “audio component carries ELD” flow.
