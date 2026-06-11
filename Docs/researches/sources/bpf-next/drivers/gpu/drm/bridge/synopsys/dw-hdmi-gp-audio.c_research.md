# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-gp-audio.c

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-gp-audio.c`
Purpose: General Purpose Audio wrapper for DW HDMI using the generic `hdmi-codec` framework rather than a custom ALSA PCM engine.

Important symbols/configuration:
- `struct snd_dw_hdmi`: only stores shared audio handoff data, child codec platform device, and a position field.
- `audio_hw_params()`: sets sample rate, channel count/allocation, non-PCM flag, sample width, and whether samples are IEC958-packed.
- `audio_mute_stream()`: toggles `dw_hdmi_audio_enable()/disable()`.
- `audio_get_eld()` and `audio_hook_plugged_cb()` expose ELD and hotplug callback plumbing to `hdmi-codec`.
- Probe registers an `hdmi-codec` child platform device with `.i2s = 1`, `.spdif = 0`, max 8 channels.

Dependencies/integration:
- Depends on DW HDMI core helper functions and `struct dw_hdmi_audio_data`.
- Delegates PCM/DMA handling to the `hdmi-codec` stack and the actual SoC audio backend.

Risks:
- `audio_shutdown()` is empty, so all shutdown behavior relies on external mute callbacks / codec lifecycle.
- The `.i2s = 1` flag is slightly counterintuitive for a “GP audio” wrapper; actual transport assumptions must be checked in parent integration.

Study notes:
- Compared with AHB audio, this file is deliberately thin and codec-centric.
- Useful when the SoC already has a standard ALSA/ASoC path and only needs HDMI codec glue.
