## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-afe-pcm.c`
- Purpose: core MT8189 AFE platform driver. It defines PCM hardware capabilities, FE DAI instances, memif/IRQ metadata, DAPM widgets/routes for memory interfaces, regmap policy, runtime PM, IRQ handling, and platform probe/remove.
- Important symbols: `mt8189_afe_hardware` sets generic ALSA limits; `mt8189_rate_transform()` maps sample rates to HW FS codes; `mt8189_set_cm()` and `mt8189_enable_cm_bypass()` program CM0/CM1 capture mux blocks; `mt8189_fe_*` handlers bind ALSA FE streams to memifs/IRQs; `memif_data[]`, `irq_data[]`, and `memif_irq_usage[]` are the main HW topology tables.
- DAPM/configuration role: this file owns a large part of the interconnect graph for UL/DL memifs, CM0/CM1 muxing, pinctrl supplies, and FE DAI exposure (`DL*`, `UL*`, `HDMI`, `UL_CM*`, `UL_ETDM_IN*`). Other DAI files plug into the same graph via shared names like `ADDA Capture`, `I2SIN0`, `PCM 0 Capture`.
- Dependencies: relies on common MediaTek AFE helpers from `../common/mtk-afe-fe-dai.h` and `../common/mtk-afe-platform-driver.h`, plus SoC-specific register/mask definitions from `mt8189-afe-common.h` and routing indices from `mt8189-interconnection.h`.
- Runtime/IRQ flow: probe allocates `struct mtk_base_afe`, initializes clocks, memifs, IRQ descriptors, sub-DAIs, regmap, runtime PM, and registers the component; `mt8189_afe_irq_handler()` scans active memifs and calls `snd_pcm_period_elapsed()` when their assigned IRQ bit is set.
- Risks: `memif_irq_usage[]` is marked `TODO` and several memifs visibly share `MT8189_IRQ_0`, so incorrect period notifications are plausible if the table is unfinished. `CM1_Enable` registers `PRE_PMU | PRE_PMD`, but `ul_cm1_event()` powers down on `SND_SOC_DAPM_POST_PMD`; that teardown branch looks unreachable from the visible widget definition. Large hand-written DAPM tables also carry typo risk.
- Study notes: read this file as the top-level assembly point. The most useful anchors are `mt8189_afe_pcm_dev_probe()`, `mt8189_memif_dai_driver[]`, `mt8189_memif_widgets[]`, `mt8189_memif_routes[]`, and the `memif_data[]`/`irq_data[]` tables.

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-adda.c`
- Purpose: analog/digital codec-path DAI driver for on-SoC ADDA, AP DMIC, and MTKAIF-related capture/playback controls.
- Important symbols: `adda_dl_rate_transform()` and `adda_ul_rate_transform()` map ALSA rates to ADDA register encodings; `mtk_adda_ul_src_enable_dmic()` programs DMIC-specific source/gain settings; `set_playback_hw_params()` and `set_capture_hw_params()` write the key ADDA SRC/IIR/SDM registers; `mt6363_vs1_vote()` coordinates an external PMIC VS1 vote.
- DAPM/configuration role: exposes `ADDA`, `ADDA_CH34`, `AP_DMIC`, and `AP_DMIC_CH34` DAIs; builds playback mixers (`ADDA_DL_CH*`), UL muxes (`ADDA_UL_Mux`, `ADDA_CH34_UL_Mux`), and ordered supplies for clocks, MTKAIF config, DMIC enable, FIFOs, and PMIC voting.
- Dependencies: uses SoC clock helpers (`mt8189-afe-clk.h`), AFE register definitions, and interconnect indices. It stores per-DAI private state in `afe_priv->dai_priv[]`, sharing ADDA private state with the AP DMIC DAIs.
- Integration role: this is the source/sink named by many routes in `mt8189-afe-pcm.c` (`ADDA Capture`, `ADDA_UL_Mux`, `AP DMIC Capture`, etc.) and by the machine driver BE links.
- Risks: several mixer entries look typo-prone, e.g. `"DL6_CH2"` in `mtk_adda_dl_ch4_mix[]` uses `I_DL6_CH1`, and `"DL8_CH2"` uses `I_DL8_CH1`; those mismatches are visible in the snippet. The UL mux enum includes `"AP_DMIC_MULTI_CH"` but the visible routes do not wire that choice. PMIC vote behavior depends on `afe_priv->pmic_regmap`, which must be populated elsewhere.
- Study notes: the fast path is `mtk_dai_adda_hw_params()` plus the DAPM event handlers `mtk_adda_ul_event()`, `mtk_adda_mtkaif_cfg_event()`, and the VS1 voter callbacks.

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-i2s.c`
- Purpose: ETDM/I2S DAI driver for `I2SIN0`, `I2SIN1`, `I2SOUT0`, `I2SOUT1`, and `I2SOUT4`, including MCLK/APLL routing and shared-port handling.
- Important symbols: `struct mtk_afe_i2s_priv` tracks per-port rate, shared-port linkage, and MCLK state; `get_etdm_rate()`/`get_etdm_inconn_rate()` map ALSA rates to ETDM register fields; `mtk_dai_i2s_config()` writes the ETDM IN/OUT register blocks; `mtk_dai_i2s_set_sysclk()` validates and stores requested MCLK.
- DAPM/configuration role: defines I2S output mixers, enable/cg/mclk/apll supplies, dummy muxes for unconnected ports, and conditional routes using `mtk_afe_i2s_share_connect()`, `mtk_afe_i2s_apll_connect()`, and related helpers.
- Dependencies: depends on common clock helpers for APLL and MCK control, SoC register macros, and FE names like `DL0`, `PCM_0_CAP_CH1`, `ADDA_UL_CH1`.
- Integration role: this file bridges memifs/interconnect outputs into external codec-facing serial ports. The machine driver later binds BE links such as `I2SOUT0_BE` and `I2SIN0_BE` to actual codecs and sets sysclk from stream params.
- Risks: `mtk_dai_i2s_config()` recursively configures `share_i2s_id`; if device-tree share properties form a cycle, there is no visible recursion guard. `I2SOUT4` uses `MT8189_I2SIN1_MCK` as its `mclk_id`, which may be intentional clock sharing but is worth verifying. Supported rate conversion helpers include values beyond the declared DAI rate mask, so some table entries are unused in this file.
- Study notes: focus on `mt8189_i2s_priv[]` for default topology and on `mt8189_dai_i2s_get_share()` for DT-driven port sharing overrides.

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-pcm.c`
- Purpose: PCM interface DAI driver for `PCM 0`, with a small DAPM graph and register programming for the on-SoC PCM block.
- Important symbols: `pcm_1x_rate_transform()` and `pcm_rate_transform()` convert ALSA rates to PCM register encodings; `mtk_dai_pcm_hw_params()` composes `pcm_con0`/`pcm_con1` for master-mode, internal-modem, I2S-format operation and writes `AFE_PCM0_INTF_CON0/1`.
- DAPM/configuration role: defines playback mixers `PCM_0_PB_CH1/CH2/CH4`, enable and clock-gate supplies, and simple input/output endpoints (`AFE_PCM_INPUT`, `AFE_PCM_OUTPUT`).
- Dependencies: uses shared interconnect indices and SoC register definitions; the machine driver exposes this as BE link `PCM_0_BE`.
- Integration role: routes selected DL and I2S capture signals into the PCM block and exposes PCM capture back into the AFE graph via names like `PCM 0 Capture`, which other files consume.
- Risks: the BE is configured as playback-only in the visible machine driver even though this DAI advertises both playback and capture. `mtk_dai_pcm_hw_params()` skips reprogramming once either DAPM stream widget is active, so rate/format changes during an already-active session rely on higher layers preventing conflicting opens.
- Study notes: this is a compact file; the key items are `mtk_dai_pcm_widgets[]`, `mtk_dai_pcm_routes[]`, and the `MT8189_DAI_PCM_0` branch in `mtk_dai_pcm_hw_params()`.

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-tdm.c`
- Purpose: TDM/HDMI-DPTX playback DAI driver for `TDM` and `TDM_DPTX`, including channel mapping, MCLK/BCLK management, and HDMI output configuration.
- Important symbols: `struct mtk_afe_tdm_priv` stores BCK/MCLK rates and selected APLL; `mtk_dai_tdm_hw_params()` computes TDM width/channel layout, programs `AFE_TDM_CON1/2`, and, for DPTX, updates `AFE_DPTX_CON`; `mtk_dai_tdm_trigger()` toggles HDMI out, DPTX, and TDM enable bits.
- DAPM/configuration role: presents HDMI channel mux controls, a `TDM Playback Route` demux selecting `TDMOUT` vs `DPTXOUT`, and supplies for BCK/MCK/APLL/CG sequencing.
- Dependencies: relies on the core APLL/MCK helpers and on the memif named `HDMI` from `mt8189-afe-pcm.c`; the machine driver wires only `TDM_DPTX_BE` in the visible snippet.
- Integration role: turns the HDMI memif stream into serialized TDM or DP-TX output, with explicit channel-start programming for 2/4/6/8-channel layouts and HDMI channel-count propagation through `AFE_HDMI_OUT_CON0`.
- Risks: `get_dptx_ch()` maps only exact 2-channel to `DPTX_CHANNEL_2`; 4/6/8-channel streams all use the 8-channel mode plus an enable mask, which is probably deliberate but should be validated against HW docs. Clock validity is enforced strictly (`mclk_rate % bck_rate == 0`), so bad machine-driver sysclk choices fail stream setup.
- Study notes: start with `mtk_dai_tdm_hw_params()` and the DAPM route table; most behavior is there.

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-interconnection.h`
- Purpose: symbolic index table for the MT8189 audio interconnect matrix inputs.
- Important symbols: `I_ADDA_UL_CH*`, `I_DMIC*`, `I_DL*`, `I_PCM_0_CAP_CH*`, `I_I2SIN*`, and `I_SRC_*` define the bit positions used by the many `SOC_DAPM_SINGLE_AUTODISABLE()` entries in the DAI and memif files.
- Configuration pattern: indices are grouped by hardware register bank ranges using offsets `I_32_OFFSET`, `I_64_OFFSET`, `I_128_OFFSET`, and `I_192_OFFSET`, matching the split register layout used by the connection macros such as `AFE_CONN018_0`, `AFE_CONN018_1`, etc.
- Integration role: this header is pure shared metadata; it is the glue that makes the DAPM mixer declarations in the other MT8189 audio files readable.
- Risks: because everything is numeric macro data, any off-by-one or wrong-source typo in consumers is hard to detect at compile time.
- Study notes: use this header as the legend when checking mixer tables elsewhere; it does not describe outputs, only input selector values.

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-nau8825.c`
- Purpose: machine driver for MT8189 boards using one of several headset/speaker codec combinations (`nau8825`, `rt5682s`, `rt5650`, `rt5682`, `es8326`, `cs35l41`) plus DP/HDMI endpoints.
- Important symbols: the static `mt8189_nau8825_dai_links[]` defines the FE/BE DPCM topology; `mt8189_common_i2s_ops`, `mt8189_nau8825_ops`, `mt8189_rtxxxx_i2s_ops`, `mt8189_cs35l41_i2s_ops`, and `mt8189_es8326_ops` configure codec-specific clocking; `mt8189_nau8825_soc_card_probe()` mutates BE link ops/init hooks based on the bound codec DAI names.
- Integration role: this is the board-level assembler on top of the AFE/DAI drivers. FE links expose user-visible PCM streams (`DL*`, `UL*`, `HDMI`, `UL_CM*`, etc.); BE links bind them to internal DAIs like `I2SOUT0`, `AP_DMIC`, `PCM 0`, and `TDM_DPTX`.
- Dependencies: uses common MediaTek soundcard helpers (`mtk_soundcard_common_probe`, `mtk_soc_card_data`) and codec headers for jack/sysclk/pll control. It assumes the DAI names exported by the earlier files match the machine link `COMP_CPU(...)` names exactly.
- Jack/UI setup: creates dedicated DP and HDMI lineout jacks and a headset jack with button mapping; headset button order differs for `ES8326` vs the other codecs.
- Risks: `mt8189_nau8825_soc_card_probe()` mutates a shared static `snd_soc_card`/dai-link array, so reuse across multiple instances would carry state. `PCM_0_BE` is marked playback-only here even though the PCM DAI itself advertises capture. The `mt8188_es8326_card` symbol name does not match the MT8189 file/theme, which looks like a naming leftover.
- Study notes: the FE/BE link table is the main artifact. For codec behavior, read the per-codec `*_hw_params()` helpers and the conditional logic in `mt8189_nau8825_soc_card_probe()`.
