# Research: sources/bpf-next/sound/mips/sgio2audio.c

Source group: `group-004232-b4b54cde4082`
Grouped report: `Docs/researches/groups/group-004232-b4b54cde4082_research.md`

## `sources/bpf-next/sound/mips/sgio2audio.c`
Purpose: ALSA driver for SGI O2 workstation audio, built around MACE audio DMA rings and the AD1843 codec helper.

Important symbols/configuration: `struct snd_sgio2audio` holds the AD1843 transport, three DMA channels, and coherent ring memory. `read_ad1843_reg()`/`write_ad1843_reg()` provide the callback transport consumed by `ad1843.c`. Mixer controls delegate almost entirely to `ad1843_get/set_gain()` and `ad1843_get/set_recsrc()`. Audio transfer is pseudo-DMA over MACE ring buffers via `snd_sgio2audio_dma_pull_frag()` and `snd_sgio2audio_dma_push_frag()`. Three per-channel IRQ handlers service capture, playback, and error restart. `snd_sgio2audio_pcm_prepare()` programs AD1843 DAC/ADC formats before channel start.

Dependencies: MIPS IP32/MACE register blocks and IRQs, ALSA PCM/control/card APIs, DMA coherent memory, and the local AD1843 helper API.

Integration role: full ALSA platform driver exposing two playback PCMs (DAC1 and DAC2) plus one capture stream, with codec mixer controls layered atop AD1843 primitives.

Risks: ring-buffer code depends on fixed packing of left/right 24-bit samples into 64-bit slots and manual pointer wrapping. Error ISR simply stops and restarts DMA, which may mask underlying faults but risks audible glitches. Hardware is programmed as `SNDRV_PCM_FORMAT_S16_LE` internally while ALSA-facing PCM advertises `S16_BE`; the conversion is effectively in the ring pack/unpack path and is easy to misread.

Study notes: separate the design into codec control (`ad1843_*`) and transport (`mace->perif.audio.*`). The three hardware channels are not generic PCM substreams; channel 0 is capture, 1/2 are playback.
