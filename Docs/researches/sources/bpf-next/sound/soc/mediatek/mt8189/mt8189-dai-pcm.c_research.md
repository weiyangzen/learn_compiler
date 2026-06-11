# Research: sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-pcm.c

Source group: `group-004370-da773bb22054`
Grouped report: `Docs/researches/groups/group-004370-da773bb22054_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-pcm.c`
- Purpose: PCM interface DAI driver for `PCM 0`, with a small DAPM graph and register programming for the on-SoC PCM block.
- Important symbols: `pcm_1x_rate_transform()` and `pcm_rate_transform()` convert ALSA rates to PCM register encodings; `mtk_dai_pcm_hw_params()` composes `pcm_con0`/`pcm_con1` for master-mode, internal-modem, I2S-format operation and writes `AFE_PCM0_INTF_CON0/1`.
- DAPM/configuration role: defines playback mixers `PCM_0_PB_CH1/CH2/CH4`, enable and clock-gate supplies, and simple input/output endpoints (`AFE_PCM_INPUT`, `AFE_PCM_OUTPUT`).
- Dependencies: uses shared interconnect indices and SoC register definitions; the machine driver exposes this as BE link `PCM_0_BE`.
- Integration role: routes selected DL and I2S capture signals into the PCM block and exposes PCM capture back into the AFE graph via names like `PCM 0 Capture`, which other files consume.
- Risks: the BE is configured as playback-only in the visible machine driver even though this DAI advertises both playback and capture. `mtk_dai_pcm_hw_params()` skips reprogramming once either DAPM stream widget is active, so rate/format changes during an already-active session rely on higher layers preventing conflicting opens.
- Study notes: this is a compact file; the key items are `mtk_dai_pcm_widgets[]`, `mtk_dai_pcm_routes[]`, and the `MT8189_DAI_PCM_0` branch in `mtk_dai_pcm_hw_params()`.
