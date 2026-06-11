# Research: sources/bpf-next/sound/pci/cs5535audio/cs5535audio.c

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/cs5535audio/cs5535audio.c`
Purpose: top-level PCI driver for CS5535/CS5536 audio, handling BAR/IRQ setup, AC’97 codec transport, mixer creation, IRQ dispatch, and ALSA card registration. Key symbols: `wait_till_cmd_acked()`, `snd_cs5535audio_codec_read/write()` implement the ACC codec command/status handshake; `snd_cs5535audio_mixer()` builds the AC’97 bus/mixer and applies generic plus OLPC quirks; `snd_cs5535audio_interrupt()` demuxes GPIO/BM0/BM1 interrupt causes and notifies PCM via `snd_pcm_period_elapsed()`. Dependencies/integration: depends on register macros and struct definitions from `cs5535audio.h`, AC’97 core APIs, `snd_cs5535audio_pcm()` from the PCM file, optional OLPC helpers, and optional PM ops via `snd_cs5535audio_pm`. Risks/study notes: codec read/write polling uses short fixed timeouts; IRQ handler assumes playback/capture substreams are valid when BM interrupts fire; `snd_card_free_on_error()` wrapper means probe failures rely on managed cleanup rather than explicit unwind.
