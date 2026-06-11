# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-pcm.c

Source group: `group-004367-803f16894ffb`
Grouped report: `Docs/researches/groups/group-004367-803f16894ffb_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-pcm.c`
- Purpose: provides the `PCM 1` DAI, its playback/capture mixers, GPIO-gated enable supply, and PCM/I2S loopback muxes.
- Important symbols: `struct mtk_afe_pcm_priv` stores interface format and clock inversion; `mtk_dai_pcm_hw_params()` assembles `PCM_INTF_CON1`; `mtk_dai_pcm_set_fmt()` maps ALSA `DAIFMT` flags into MT8186-specific PCM format/inversion bits.
- Dependencies: `regmap`, `sound/pcm_params.h`, `mt8186-afe-common.h`, `mt8186-afe-gpio.h`, `mt8186-interconnection.h`.
- Integration role: machine-driver BE link `PCM 1` connects this CPU DAI to the `bt-sco` codec; DAPM routes also expose hostless loopback paths through `I2S0` and `I2S3`.
- Risks: if either playback or capture widget is already active, `hw_params()` returns early and leaves the current register state untouched; most behavior is hardcoded for one external-modem/master-mode profile, with only format and inversion configurable; both loopback muxes drive the same register bit.
- Study notes: the file header says “I2S Control” although the implementation is PCM-centric, so grepping by comment text is misleading.
