# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_audio.c

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_audio.c`
- Purpose: HDMI audio enable/disable and audio infoframe programming for the DRM bridge audio hooks.
- Important symbols: `msm_hdmi_audio_update()` computes N/CTS via `drm_hdmi_acr_get_n_cts()`, sets packet control bits, audio layout, FIFO watermark, and enables/disables the audio engine; `msm_hdmi_bridge_audio_prepare()` validates sample rates, updates connector audio infoframe state, and flips `hdmi->audio.enabled`; `msm_hdmi_bridge_audio_shutdown()` clears connector audio infoframe state and disables audio.
- Dependencies/configuration: depends on DRM HDMI helpers/state helpers and `sound/hdmi-codec.h`; only operates when `connector->display_info.is_hdmi` is true.
- Integration role: called from bridge audio callbacks in `hdmi_bridge.c`; interacts with `hdmi->power_on` and `hdmi->pixclock` to avoid sending audio without active video.
- Risks: supported sample rates are hard-coded; no explicit locking around `hdmi->audio` or register writes here, so correctness assumes bridge call ordering and higher-level serialization; audio is silently disabled if video timing state is absent.
- Study notes: watch the N adjustment for 88.2/96/176.4/192 kHz modes, where the driver halves or quarters `N` and uses the hardware multiplier field instead.
