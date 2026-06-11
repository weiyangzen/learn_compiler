# Research: sources/bpf-next/sound/pci/cs5535audio/cs5535audio_pm.c

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/cs5535audio/cs5535audio_pm.c`
Purpose: suspend/resume support for CS5535 audio. Key symbols: `snd_cs5535audio_suspend()` transitions ALSA power state, suspends AC’97, snapshots PRD addresses for active DMA streams, then asserts `ACC_CODEC_CNTL_LNK_SHUTDOWN`; `snd_cs5535audio_resume()` warms the AC-link reset, waits for `PRM_RDY_STS`, reruns each active substream’s `.prepare()`, restores PRDs, resumes AC’97, and returns to D0. Integration role: exported as `snd_cs5535audio_pm` and wired into the PCI driver only when `CONFIG_PM_SLEEP` is enabled. Risks/study notes: restore assumes each substream’s `prepare` op is safe to call during resume and sufficient to rebuild hardware state; the fixed 50-iteration warm-reset poll is tight for slow hardware.
