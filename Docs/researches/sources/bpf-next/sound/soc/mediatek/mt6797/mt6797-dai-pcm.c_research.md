# Research: sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-dai-pcm.c

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-dai-pcm.c`
Implements two modem/PCM interface DAIs with DAPM widgets for interconnect taps and `hw_params` logic that builds `PCM_INTF_CON1` or `PCM2_INTF_CON` control words. Important symbols are the local enums describing bit semantics, `mtk_dai_pcm_hw_params()`, and the `symmetric_rate`/`symmetric_sample_bits` DAI flags. Dependencies are `mt6797_rate_transform()`, interconnection IDs, and register macros from `mt6797-reg.h`. Risks: the code computes and stores inversion/master/slave flags only as fixed policy, not from machine-driver format negotiation, so this DAI is effectively hardwired to one PCM mode configuration.
