# Research: sources/bpf-next/sound/hda/core/component.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/core/component.c`
Purpose: glue between HDA core and DRM audio components for HDMI/DP power, ELD, and audio-rate synchronization.

Important symbols/configuration:
- Display-power helpers: `snd_hdac_set_codec_wakeup()`, `snd_hdac_display_power()`.
- DRM interaction APIs: `snd_hdac_sync_audio_rate()`, `snd_hdac_acomp_get_eld()`.
- Component lifecycle: `snd_hdac_acomp_init()`, `snd_hdac_acomp_exit()`, `snd_hdac_acomp_register_notifier()`.

Dependencies:
- Linux component framework and `struct drm_audio_component`.
- HDA bus mutex `bus->lock` for serialized power-state tracking.

Integration role:
- Lets controller/codec drivers request display power and communicate audio link state to graphics drivers without directly depending on DRM internals.

Risks:
- `display_power_status` is a bitmask/refset, not a refcount; multiple identical enables on one index do not stack.
- Binding correctness depends on both component ops and optional `audio_ops` being filled by the DRM side.

Study notes:
- `snd_hdac_display_power()` deliberately toggles codec wake override after `get_power()` to refresh link state.
