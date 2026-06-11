# Research: sources/bpf-next/sound/soc/cirrus/ep93xx-pcm.c

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/cirrus/ep93xx-pcm.c`
- Purpose: minimal EP93xx PCM platform glue on top of generic DMAengine PCM.
- Key symbols/config: `ep93xx_pcm_hardware` sets 32-byte minimum period, 128 KiB max buffer, 32-entry FIFO; `ep93xx_dmaengine_pcm_config` points generic PCM code at that hardware profile and prealloc size.
- Integration/risks/study: exported `devm_ep93xx_pcm_platform_register()` is called from `ep93xx-i2s.c` probe; the file has no controller-specific interrupt or pointer logic of its own. Risk surface is low here; most behavior is delegated to `snd_dmaengine_pcm`.
