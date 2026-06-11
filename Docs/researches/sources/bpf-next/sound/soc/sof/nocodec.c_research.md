# Research: sources/bpf-next/sound/soc/sof/nocodec.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/nocodec.c`
- Purpose: dummy ASoC machine/card driver that exposes SOF back-end DAIs without a real codec.
- Important symbols/configuration: global `sof_nocodec_card`; `sof_nocodec_bes_setup()` creates one BE `snd_soc_dai_link` per DAI driver using `snd_soc_dummy_dlc`; `sof_nocodec_probe()` pulls `mach_params` from `platform_data` and registers the card.
- Dependencies/integration: uses SOF DAI drivers produced by platform descriptors and `sof_pcm_dai_link_fixup()` for BE parameter fixing.
- Risks: card object is global and mutable, so this code assumes only trivial/single-instance usage; BE link naming and platform binding come from parent device identity.
- Study notes: useful to understand how SOF can run in topology/driver validation scenarios without codec-specific machine glue.
