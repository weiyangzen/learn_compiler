# Research: sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-dai-pcm.c

Source group: `group-004373-f45daba91a09`
Grouped report: `Docs/researches/groups/group-004373-f45daba91a09_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-dai-pcm.c`
- Purpose: backend driver for the PCM interface (`PCM1`) with playback/capture routing, clock-domain selection, and PCM bus format programming.
- Important symbols/config:
  - `struct mtk_dai_pcmif_priv`: stores master/slave, LRCK/BCK polarity, and format.
  - `mtk_dai_pcm_rates[]` and `mtk_dai_pcm_mode()`: PCM mode encoding for supported rates.
  - `mtk_dai_pcm_configure()`: programs `PCM_INTF_CON1/2` based on runtime rate, sample bits, format, inversion, and master/slave mode.
  - `mtk_dai_pcm_prepare()`: only reconfigures when neither playback nor capture widget is active.
  - `mtk_dai_pcm_set_fmt()`: accepts `I2S`, `DSP_A`, `DSP_B` and inversion/provider flags.
  - DAPM widgets/routes: `I002/I003`, `O000/O001`, `PCM_EN`, `aud_asrc11`, `aud_asrc12`, `aud_pcmif`.
- Dependencies:
  - `mt8195_afe_fs_timing()` from the core AFE file.
  - Clock supply names registered by audsys clock code.
- Integration role: machine-driver BE `PCM1_BE`; provides a smaller serial audio/modem-style interface connected to internal nodes `I002/I003` and `O000/O001`.
- Risks:
  - Advertised `SNDRV_PCM_RATE_8000_48000` is broader than `mtk_dai_pcm_mode()` support; `12k`/`24k` are exposed by the rate mask but have no mapping and will fail at configure time.
  - Slave-mode comment explicitly says ASRC setup is still TODO.
  - Format enum includes `EIAJ`, but `set_fmt()` never selects it.
- Study notes:
  - This file is much simpler than ETDM; use it to understand the basic MediaTek DAI pattern before reading ETDM.
  - Configuration is deferred to `prepare()`, not `hw_params()`.
