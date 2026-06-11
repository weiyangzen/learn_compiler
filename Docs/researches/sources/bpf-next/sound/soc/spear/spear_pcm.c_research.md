# Research: sources/bpf-next/sound/soc/spear/spear_pcm.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/spear/spear_pcm.c`
- Purpose: thin common DMAengine PCM registration helper for SPEAr ASoC drivers.
- Important symbols/config: `spear_pcm_hardware` fixes small buffer/period sizes; `devm_spear_pcm_platform_register()` fills a caller-owned `snd_dmaengine_pcm_config`, sets a compat DMA filter, and registers PCM with `NO_DT | COMPAT` flags.
- Dependencies/integration/risks: intended to be called by SPEAr endpoint drivers that still use platform-data DMA filters. Study note: this file is the transport glue that makes `spdif_in.c` and `spdif_out.c` share a consistent PCM profile.
