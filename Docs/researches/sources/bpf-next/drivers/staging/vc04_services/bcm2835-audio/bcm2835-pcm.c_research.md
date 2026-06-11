# Research: sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835-pcm.c

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835-pcm.c`
- Purpose: ALSA PCM playback implementation, including open/close, prepare, trigger, pointer, indirect transfer, and GPU completion accounting.
- Important symbols/configuration: playback hardware caps `snd_bcm2835_playback_hw` and SPDIF variant; completion handler `bcm2835_playback_fifo`; open path `snd_bcm2835_playback_open_generic`; prepare `snd_bcm2835_pcm_prepare`; indirect DMA-style transfer via `snd_pcm_indirect_playback_transfer`; trigger/pointer ops; `snd_bcm2835_new_pcm`.
- Dependencies: ALSA PCM core/indirect helpers, `bcm2835.h`, transport callbacks `bcm2835_audio_*`.
- Integration role: converts ALSA playback semantics into VCHIQ-backed buffered writes to VideoCore firmware.
- Risks: SPDIF open disallows any other already-open stream via `if (spdif && chip->opened)`, which is intentionally restrictive but easy to miss; `runtime->delay` interpolation assumes playback rate and wall clock stay close enough; `bcm2835_playback_fifo()` treats completion bytes `>= buffer_size` as XRUN/stop, so bad firmware accounting can force stream teardown; only `U8` and `S16_LE` are exposed for normal playback.
- Study notes: the data path is indirect, not DMA-to-hardware: ALSA buffer -> `snd_pcm_indirect_*` -> `bcm2835_audio_write()` -> VCHIQ messages/bulk transfer.
