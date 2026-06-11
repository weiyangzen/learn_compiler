# Research: sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7511_audio.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7511_audio.c`
- Purpose: HDMI audio programming for the ADV7511 bridge via the DRM bridge HDMI-audio hooks.
- Important symbols: `adv7511_calc_cts_n()` and `adv7511_update_cts_n()` compute/program HDMI audio clock recovery; `adv7511_hdmi_audio_prepare()` maps ALSA/HDMI codec formats to ADV7511 register fields; startup/shutdown enable or clear packet generation and infoframes.
- Dependencies: ALSA HDMI codec APIs, DRM HDMI state helper, regmap access via `struct adv7511`.
- Integration role: optional feature module backing `.hdmi_audio_*` bridge ops from `adv7511_drv.c`.
- Risks: sample-rate switch has no default initialization for unsupported rates beyond immediate `-EINVAL`; SPDIF/I2S differences are encoded via several independent register writes and state fields.
- Study notes: the driver updates the connector’s HDMI audio infoframe through DRM helpers rather than assembling packets entirely by hand.
