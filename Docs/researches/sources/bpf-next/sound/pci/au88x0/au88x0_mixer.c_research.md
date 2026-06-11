# Research: sources/bpf-next/sound/pci/au88x0/au88x0_mixer.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_mixer.c`
Purpose: AC97 mixer/card-level mixer setup for AU88x0.

Important symbols/configuration: `snd_vortex_mixer()` creates an AC97 bus with `vortex_codec_write/read`, instantiates the codec, derives `vortex->isquad` from `ext_id`, and removes two mono master controls. `remove_ctl()` is a small helper around `snd_ctl_remove_id()`.

Dependencies: ALSA AC97 APIs plus codec MMIO accessors from core code.

Integration role: bridges the low-level AC97 transport in `au88x0_core.c` to ALSA mixer controls and channel capability detection.

Risks: `vortex->isquad` depends on a raw `ext_id & 0x80` check, so quad detection is codec-specific. Control removal is name-based and assumes AC97 default control naming.

Study notes: this file is narrow in scope; most actual mixer signal routing lives in `au88x0_core.c`, not here.
