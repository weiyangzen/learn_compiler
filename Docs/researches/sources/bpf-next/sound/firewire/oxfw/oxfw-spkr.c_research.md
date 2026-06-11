# Research: sources/bpf-next/sound/firewire/oxfw/oxfw-spkr.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/oxfw/oxfw-spkr.c`
- Purpose: Adds mixer controls for legacy “firewire-speakers” compatible devices via AV/C Feature function-block mute/volume commands.
- Important symbols: `struct fw_spkr`; `avc_audio_feature_mute()` and `...volume()` perform AV/C feature transactions; ALSA control callbacks `spkr_mute_get/put()` and `spkr_volume_get/put()` expose switch/volume controls.
- Dependencies: FCP AV/C transport, ALSA control API, and `oxfw->spec` being repurposed as a `struct fw_spkr *` for these devices.
- Integration role: Optional quirk path for Griffin FireWave and LaCie speakers, preserving old userspace control naming.
- Risks: `oxfw->spec` is used as a typeless side-channel for multiple unrelated quirk structs across the driver; volume channel remapping via `channel_map[]` is non-obvious and easy to break.
- Study notes: The code supports both per-channel writes and a master-style write when all requested volumes are equal.
