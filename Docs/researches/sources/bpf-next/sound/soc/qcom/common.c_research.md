# Research: sources/bpf-next/sound/soc/qcom/common.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/qcom/common.c`
Purpose: Shared Qualcomm machine-driver utilities for card DT parsing and jack setup. Important symbols: `qcom_snd_parse_of()` parses card name, widgets/routes/pin-switches/aux-devs, allocates DAI links from child nodes, distinguishes DPCM frontend/backend based on presence of `platform`/`codec` children, and assigns link IDs from `sound-dai` args; `qcom_snd_wcd_jack_setup()` creates a headset jack once and associates it with TX codec DMA DAIs; `qcom_snd_dp_jack_setup()` builds DP output jacks dynamically. Dependencies: OF/AoSC parsers, Q6AFE port IDs, jack APIs, and `common.h`. Integration role: common substrate for multiple Qualcomm machine drivers, analogous to Meson card utils but with DPCM-centric QCOM conventions. Risks/study notes: link classification is structural and assumes child-node naming conventions (`cpu`, `platform`, `codec`); invalid LPASS port IDs are rejected early.
