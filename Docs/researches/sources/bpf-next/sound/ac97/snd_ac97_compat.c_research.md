# Research: sources/bpf-next/sound/ac97/snd_ac97_compat.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/ac97/snd_ac97_compat.c`
Bridges the new AC97 bus model to the legacy `struct snd_ac97` interface. Important symbols are `snd_ac97_compat_alloc/release`, the compat `snd_ac97_bus_ops`, and the compat implementation of `snd_ac97_reset` that reuses `snd_ac97_bus_scan_one()` and masked ID matching. Dependencies are legacy ALSA AC97 types plus new `ac97_controller`/`ac97_codec_device`; integration role is migration support for older codec drivers. Risks/study notes: compat objects are real devices with their own release callback, and behavior after controller removal is mediated by `ac97_unbound_ctrl`.
