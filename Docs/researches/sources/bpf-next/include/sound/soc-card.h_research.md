# Research: sources/bpf-next/include/sound/soc-card.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc-card.h`
- Purpose: convenience API around `struct snd_soc_card`.
- Important symbols/config: nested mutex helpers distinguish root vs runtime lock subclasses; exported helpers cover jack creation, card PM hooks, probe/remove, bias level transitions, dynamic DAI-link add/remove, PCI SSID set/get, drvdata storage, and codec-DAI lookup by name.
- Dependencies/integration/risk: depends on the main ASoC card type from `soc.h`; used by machine drivers and core code to keep locking and helper semantics consistent. Risk note: `snd_soc_card_get_codec_dai()` only inspects codec index 0 on each runtime, so it is not a general multi-codec search.
