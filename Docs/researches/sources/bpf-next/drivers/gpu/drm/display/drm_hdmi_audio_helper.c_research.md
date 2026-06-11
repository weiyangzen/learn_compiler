# Research: sources/bpf-next/drivers/gpu/drm/display/drm_hdmi_audio_helper.c

Source group: `group-001625-9c4565ad80ce`
Grouped report: `Docs/researches/groups/group-001625-9c4565ad80ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_hdmi_audio_helper.c`
- Purpose: wraps a DRM connector as an ALSA `hdmi-codec` platform device, so connector-specific HDMI audio operations can be exposed through standard codec callbacks.
- Important symbols: `drm_connector_hdmi_audio_init()`, `drm_connector_hdmi_audio_plugged_notify()`, and the `drm_connector_hdmi_audio_ops` callback table. Required connector callbacks are `prepare` and `shutdown`; `startup` and `mute_stream` are optional.
- Dependencies/integration: depends on `sound/hdmi-codec.h`, `platform_device_register_data()`, OF graph parsing, and connector-owned `hdmi_audio` state. `get_dai_id()` matches a device-tree endpoint port against `connector->hdmi_audio.dai_port`.
- Data flow: ALSA calls into wrapper functions, which forward to `connector->hdmi_audio.funcs`. ELD is copied from `connector->eld` under `eld_mutex`. Plug state callbacks are registered via `hook_plugged_cb()` and replayed immediately with `last_state`.
- Risks: this file only provides init and runtime notification; no unregister helper is visible here, so lifetime management depends on whoever owns `connector->hdmi_audio.codec_pdev`. `mute_stream()` returns `-ENOTSUPP` when absent, which callers must tolerate.
- Study notes: this is intentionally thin glue. The connector driver owns actual audio hardware sequencing, while this helper standardizes codec device creation and hotplug/ELD reporting.
