# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_bridge.c

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_bridge.c`
- Purpose: DRM bridge implementation for MSM HDMI, covering power sequencing, mode timing programming, EDID reads, HPD notification, TMDS clock validation, and HDMI/audio/vendor infoframe handling.
- Important symbols: `msm_hdmi_bridge_atomic_pre_enable()` and `_post_disable()` coordinate runtime PM, PHY resources, extp clock, audio update, infoframes, PHY power, and HDCP; `msm_hdmi_set_timings()` converts DRM mode timing into HDMI controller register programming; `msm_hdmi_bridge_write_*_infoframe()` and `clear_*_infoframe()` translate HDMI infoframe byte streams into hardware register layouts; `msm_hdmi_bridge_tmds_char_rate_valid()` checks whether the requested TMDS rate can be produced by the clock stack.
- Dependencies/configuration: relies on DRM atomic bridge helpers, EDID helpers, HDMI helper/state helper APIs, and HDMI core helpers from `hdmi.h`; uses `pm_runtime_resume_and_get()` and optional `extp_clk`.
- Integration role: this is the central DRM-facing object created by `msm_hdmi_bridge_init()` and attached to the encoder; it drives `hdmi->phy`, updates audio via `hdmi_audio.c`, and emits HPD notifications via scheduled work.
- Risks: `msm_hdmi_power_on()` ignores `pm_runtime_resume_and_get()` return value; `power_off()` uses a fixed `mdelay(20)`-style wait before disabling clocks; infoframe writers depend on exact hardware-specific packing, especially AVI and vendor frames; `atomic_pre_enable()` assumes a connector is present for the encoder in the atomic state.
- Study notes: bridge ops advertise HPD, detect, EDID, HDMI infoframe, and audio support; the hotplug path is asynchronous through `hpd_work`, not direct from IRQ context.
