# Research: sources/bpf-next/sound/pci/atiixp_modem.c

Source group: `group-004237-8299717f6dc6`
Grouped report: `Docs/researches/groups/group-004237-8299717f6dc6_research.md`

## `sources/bpf-next/sound/pci/atiixp_modem.c`
- Purpose: ALSA PCI driver for ATI IXP MC97 modem controllers; structurally mirrors `atiixp.c` but with modem-specific register map and simpler PCM feature set.
- Important symbols: modem-flavored `ATI_REG_*` definitions, `struct atiixp_modem`, playback/capture DMA ops, `snd_atiixp_codec_write()` special-case for `AC97_GPIO_STATUS`, and probe path `__snd_atiixp_probe()`.
- Dependencies/integration: uses ALSA core/PCM/AC97 like the audio driver, but exposes a modem-class PCM device and programs line-rate registers directly in `snd_atiixp_pcm_hw_params()`.
- Risks: same NULL-codec concern in suspend/resume loops; rate support is constrained through a manual list rather than broad capability discovery; a number of structures/flow paths are cloned from `atiixp.c`, so fixes likely need to be mirrored.
- Study notes: easiest way to read this file is as a modem-specialized fork of the audio driver; compare matching functions across the two files.
