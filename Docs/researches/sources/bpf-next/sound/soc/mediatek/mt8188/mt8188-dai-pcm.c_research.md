# Research: sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-pcm.c

Source group: `group-004368-51eae34d2f80`
Grouped report: `Docs/researches/groups/group-004368-51eae34d2f80_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-pcm.c`
- Purpose: implements the PCM interface DAI, with playback/capture DAPM routes, format/master/slave configuration, and rate-dependent register programming.
- Important symbols: `struct mtk_dai_pcmif_priv` stores cached format/inversion/master-slave settings from `set_fmt`; `mtk_dai_pcm_mode()` maps a small set of rates to hardware mode values; `mtk_dai_pcm_configure()` writes `PCM_INTF_CON1/2`; `mtk_dai_pcm_prepare()` lazily programs the block when neither direction is already active.
- Dependencies: ALSA SoC DAI/DAPM APIs, regmap, shared rate helper `mt8188_afe_fs_timing()`, and audsys clock supplies `aud_asrc11`, `aud_asrc12`, `aud_pcmif`.
- Integration role: registered as `"PCM1"` with symmetric playback/capture capabilities and linked into the overall routing graph via mixers `O000`/`O001` and capture endpoints `I002`/`I003`.
- Risks: `mtk_dai_pcm_configure()` uses `dai->symmetric_sample_bits` as `bit_width`; in this driver that field is configured as the boolean constraint flag `1`, not the runtime sample width, so the PCM bit-width/word-length programming looks suspect. Slave mode includes a `TODO` for ASRC handling, so that path is incomplete in the visible code.
- Study notes: clock-domain selection distinguishes 8 kHz-family and 44.1 kHz-family rates via `runtime->rate % 8000`. DSP A/B formats force a short sync length of 1; I2S-style formats use the sample-bit width.
