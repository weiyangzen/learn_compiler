# Research: sources/bpf-next/sound/soc/cirrus/ep93xx-pcm.h

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/cirrus/ep93xx-pcm.h`
- Purpose: tiny header exposing the EP93xx PCM platform registration helper.
- Key symbols/config: single prototype `devm_ep93xx_pcm_platform_register(struct device *dev)`.
- Integration/risks/study: included by `ep93xx-i2s.c`; this is the boundary between the EP93xx DAI driver and the generic DMAengine PCM wrapper.
