# Research: sources/bpf-next/sound/soc/qcom/sdw.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/sdw.c`
- Purpose: shared Qualcomm SoundWire helper layer for machine drivers.
- Key symbols: `qcom_snd_is_sdw_dai()` defines which CPU DAI IDs need SDW handling; exported lifecycle helpers are `qcom_snd_sdw_startup()`, `qcom_snd_sdw_prepare()`, `qcom_snd_sdw_get_stream()`, `qcom_snd_sdw_shutdown()`, `qcom_snd_sdw_hw_free()`.
- Integration: startup allocates an `sdw_stream_runtime`, binds it to codec DAIs, optionally mirrors channel maps back to some overlapping DSP-bypass IDs (`RX_CODEC_DMA_RX_0`, `TX_CODEC_DMA_TX_3`); prepare enables the stream once per caller-managed flag.
- Dependencies: SoundWire core API, ALSA SoC runtime iteration, Qualcomm LPASS/Q6AFE DAI ID namespaces.
- Risks / study notes: `shutdown()` unconditionally calls `sdw_release_stream(sruntime)` without a null check; helper behavior depends on callers pairing `prepare`/`hw_free` with a persistent boolean.
