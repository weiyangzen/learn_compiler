# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-lpass-ports.h

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6dsp-lpass-ports.h`
- Purpose: small interface header for building Qualcomm QDSP6 LPASS backend DAI tables and DT DAI-name translation.
- Key symbols: `struct q6dsp_audio_port_dai_driver_config` packages optional `probe`/`remove` hooks plus per-bus `snd_soc_dai_ops` pointers for HDMI, SLIMbus, I2S, TDM, DMA, USB.
- Exports: `q6dsp_audio_ports_set_config()` returns a generated `snd_soc_dai_driver` array and count; `q6dsp_audio_ports_of_xlate_dai_name()` maps OF phandle args to DAI names.
- Dependencies: ALSA SoC core types (`snd_soc_dai`, `snd_soc_dai_ops`, `snd_soc_component`), OF phandle parsing, device model.
- Study notes / risks: this is only a contract layer; lifetime/ownership of returned DAI arrays and exact mapping policy live elsewhere.
