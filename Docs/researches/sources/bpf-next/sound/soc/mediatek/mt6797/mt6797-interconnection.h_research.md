# Research: sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-interconnection.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-interconnection.h`
Small but important map from logical signal names to AFE connection matrix input indices. Symbols like `I_ADDA_UL_CH1`, `I_DL1_CH1`, `I_PCM_1_CAP_CH1`, and `I_I2S2_CH2` are consumed by DAPM mixer macros across MT6797 sub-DAI files. Integration role is register-ABI glue: these numeric IDs are baked into `SOC_DAPM_SINGLE_AUTODISABLE()` bit positions. Study note: if hardware revisions change connection numbering, this header is the first place that must be audited.
