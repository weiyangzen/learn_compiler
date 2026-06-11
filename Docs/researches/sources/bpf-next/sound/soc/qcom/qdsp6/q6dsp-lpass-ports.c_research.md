# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-lpass-ports.c

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-lpass-ports.c`
- Purpose: static registry of LPASS/AFE DAI descriptors plus helper functions to translate DT IDs to DAI names and to attach the correct `snd_soc_dai_ops` set per port type.
- Important symbols/config: large mutable `q6dsp_audio_fe_dais[]` table, generator macros for MI2S/TDM/DP/codec-DMA DAIs, `q6dsp_audio_ports_of_xlate_dai_name()`, and `q6dsp_audio_ports_set_config()`.
- Dependencies: ALSA SoC types, port IDs from `dt-bindings/sound/qcom,q6afe.h`, and per-port op-set config from `q6dsp-lpass-ports.h`.
- Integration role: shared DAI-description source for LPASS-facing drivers such as `q6apm-lpass-dais.c`; callers provide op tables and receive a populated `snd_soc_dai_driver` array.
- Risks: `q6dsp_audio_fe_dais[]` is a global mutable array, and `q6dsp_audio_ports_set_config()` rewrites its `ops` fields in place, so multiple consumers with different configs would race/share state; name translation is linear search over the whole table.
- Study notes: the file is mostly declarative data. The important runtime logic is the `id`-range switch in `q6dsp_audio_ports_set_config()`, which classifies each port into HDMI, SLIMbus, I2S, TDM, DMA, or USB op families.
