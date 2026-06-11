# Research: sources/bpf-next/sound/pci/via82xx_modem.c

Source group: `group-004260-49cb49706735`
Grouped report: `Docs/researches/groups/group-004260-49cb49706735_research.md`

## `sources/bpf-next/sound/pci/via82xx_modem.c`
- Purpose: AC'97 modem variant of the VIA82xx driver, adapted from the audio driver for modem playback/capture on PCI device `0x3068`.
- Important symbols/configuration: simpler `struct via82xx_modem`; modem register blocks `MO` and `MI`; module params limited to `index`, `id`, `ac97_clock`; PCM hardware is mono-only with constrained rates `{8000, 9600, 12000, 16000}`.
- Dependencies: ALSA core/PCM/AC97 plus Linux PCI/IRQ/io APIs; uses the same scatter-gather table concept as the audio driver but programs modem-specific AC97 registers like `AC97_LINE1_RATE` and `AC97_LINE1_LEVEL`.
- Integration role: `snd_via82xx_chip_init()` enables MC97 secondary codec access, `snd_via82xx_mixer_new()` creates an AC97 bus with `AC97_SCAP_SKIP_AUDIO`, and `snd_via686_pcm_new()` exposes one modem PCM with playback and capture streams.
- Risks: `snd_via82xx_pcm_trigger()` treats `SNDRV_PCM_TRIGGER_SUSPEND` like start rather than stop/resume handling, which is suspicious; `chip_type` and `revision` parameters are passed through create/probe but not meaningfully used; the codec wait always sleeps 500 ms with no `nodelay` override.
- Study notes: read this as a stripped-down fork of `via82xx.c`; the main deltas are MC97 initialization, the AC97 secondary-codec path, the reduced PCM constraints, and the simpler interrupt/pointer logic.
