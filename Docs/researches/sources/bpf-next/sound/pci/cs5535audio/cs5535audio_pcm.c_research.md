# Research: sources/bpf-next/sound/pci/cs5535audio/cs5535audio_pcm.c

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/cs5535audio/cs5535audio_pcm.c`
Purpose: ALSA PCM implementation for CS5535 audio, including hardware capability tables, PRD-ring construction, trigger/pointer logic, and stream open/prepare/close hooks. Key symbols: `cs5535audio_build_dma_packets()` allocates a PRD list with one extra jump descriptor for looping; `snd_cs5535audio_hw_params()` caches DMA buffer info and programs PRD; stream-specific DMA ops tables abstract BM0 playback vs BM1 capture registers; `snd_cs5535audio_pcm_pointer()` derives the ALSA position from the current DMA pointer register. Dependencies/integration: depends on `cs5535audio_dma_ops` from the header, AC’97 rate programming (`snd_ac97_set_rate` / `snd_ac97_update_power`), and OLPC capture open/close helpers. Risks/study notes: driver advertises continuous rates down to 4k but actual runtime rates are constrained by AC’97 capability masks; pointer logic logs and returns 0 on out-of-range DMA pointers; descriptor memory is 32-bit-address-assumed by design; pause/resume just manipulates BM command bits, so suspend correctness depends on the PM file restoring PRD/rates.
