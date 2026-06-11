# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-tdm.c

Source group: `group-004367-803f16894ffb`
Grouped report: `Docs/researches/groups/group-004367-803f16894ffb_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-hw-gain.c`
- Purpose: registers two hardware-gain DAIs (`HW Gain 1`, `HW Gain 2`) with ALSA controls, DAPM widgets, and interconnect routes.
- Important symbols: `mtk_hw_gain_event()` resets current and target gain to zero on `SND_SOC_DAPM_PRE_PMU` so the block ramps from silence; `mtk_dai_gain_hw_params()` programs rate and `sample per step`; `mt8186_dai_hw_gain_register()` publishes the DAI bundle into `afe->sub_dais`.
- Dependencies: `regmap`, `mt8186-afe-common.h` for register/DAI IDs and helper APIs, `mt8186-interconnection.h` for matrix input bit positions.
- Integration role: exposes two symmetric playback/capture DAIs and volume controls (`HW Gain 1 Volume`, `HW Gain 2 Volume`) that other routes can feed from or consume.
- Risks: gain2 setup reuses `GAIN1_*`/`AFE_GAIN1_CUR_MASK_SFT` macros, which works only if both hardware blocks stay layout-compatible; `sample per step` uses hardcoded magic values (`0x40` vs `0x0`); widget-name string matching is part of control flow.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-i2s.c`
- Purpose: implements `CONNSYS_I2S` plus four regular I2S DAIs, including low-jitter selection, MCLK/APLL management, DAPM routing, loopback muxes, and shared-clock support.
- Important symbols: `struct mtk_afe_i2s_priv` caches per-port rate, low-jitter flag, shared-port ID, and MCLK/APLL settings; `mtk_dai_i2s_config()` programs `AFE_I2S_CON*`; `mtk_dai_i2s_set_sysclk()` validates requested MCLK against the chosen APLL and stores the result; `mt8186_dai_i2s_set_share()` exports clock sharing setup to machine drivers.
- Dependencies: `mt8186-afe-clk.h`, `mt8186-afe-gpio.h`, `mt8186-afe-common.h`, `mt8186-interconnection.h`, `regmap`, PCM format helpers. It also depends on helper functions such as `mt8186_rate_transform()`, `mt8186_get_apll_by_rate()`, `mt8186_mck_enable()`, and GPIO mux requests.
- Integration role: this is the main digital serial-audio routing layer for MT8186. The machine driver later uses it to share `I2S1 -> I2S0` and `I2S2 -> I2S3`, and to drive headset/HDMI links.
- Risks: several DAPM decisions depend on software-cached fields (`rate`, `mclk_rate`, `low_jitter_en`) being set before routes power up; `share_i2s_id` recursion in `mtk_dai_i2s_config()` has no cycle guard; `set_sysclk()` only mirrors to the shared port when `share_i2s_id > 0`, which is asymmetric; many register writes use opaque masks like `0xffffeffa`.
- Study notes: `CONNSYS_I2S` is special-cased with ASRC calibration programming and trigger-time enable/disable; the low-jitter kcontrols only update private state, while actual HD clock paths are realized through conditional DAPM routes.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-pcm.c`
- Purpose: provides the `PCM 1` DAI, its playback/capture mixers, GPIO-gated enable supply, and PCM/I2S loopback muxes.
- Important symbols: `struct mtk_afe_pcm_priv` stores interface format and clock inversion; `mtk_dai_pcm_hw_params()` assembles `PCM_INTF_CON1`; `mtk_dai_pcm_set_fmt()` maps ALSA `DAIFMT` flags into MT8186-specific PCM format/inversion bits.
- Dependencies: `regmap`, `sound/pcm_params.h`, `mt8186-afe-common.h`, `mt8186-afe-gpio.h`, `mt8186-interconnection.h`.
- Integration role: machine-driver BE link `PCM 1` connects this CPU DAI to the `bt-sco` codec; DAPM routes also expose hostless loopback paths through `I2S0` and `I2S3`.
- Risks: if either playback or capture widget is already active, `hw_params()` returns early and leaves the current register state untouched; most behavior is hardcoded for one external-modem/master-mode profile, with only format and inversion configurable; both loopback muxes drive the same register bit.
- Study notes: the file header says “I2S Control” although the implementation is PCM-centric, so grepping by comment text is misleading.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-src.c`
- Purpose: implements two hardware SRC DAIs with rate bookkeeping, coefficient selection, ASRC parameter programming, and DAPM enable sequencing.
- Important symbols: `struct mtk_afe_src_priv` stores input (`dl_rate`) and output (`ul_rate`) rates; `get_iir_coeff()` selects hardcoded filter tables for supported downsampling pairs; `mtk_set_src_1_param()` and `mtk_set_src_2_param()` program the two ASRC register banks; `mtk_hw_src_event()` performs pre-power configuration and start/stop toggling.
- Dependencies: `regmap`, `mt8186-afe-common.h`, `mt8186-interconnection.h`, plus `mt8186_rate_transform()`.
- Integration role: exposes `HW_SRC_1` and `HW_SRC_2` DAIs to the broader graph, including hostless links in the machine driver and input routes from DL memifs, `I2S0`, and `HW_GAIN2`.
- Risks: only a limited set of `rate_in -> rate_out` pairs has coefficients; unsupported downsampling combinations fail late during DAPM power-up, not at link setup time; the block only powers when both cached rates are nonzero; the SRC1/SRC2 programming paths are near-duplicates and easy to diverge.
- Study notes: upsampling or equal-rate cases disable IIR rather than erroring. Frequency programming uses fixed hardware “mode words” from `mtk_get_src_freq_mode()`.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-interconnection.h`
- Purpose: defines symbolic input-port indices for the MT8186 audio interconnect matrix.
- Important symbols: `I_*` macros for DL/UL memifs, I2S endpoints, PCM capture taps, gain outputs, SRC outputs, and TDM inputs; `I_32_OFFSET` marks signals that live in the secondary `_1` connection-register bank.
- Dependencies: consumed by DAPM mixer switch declarations across the MT8186 DAI sources.
- Integration role: this header is the glue between human-readable source names (`DL1_CH1`, `GAIN2_OUT_CH2`, `CONNSYS_I2S_CH1`) and the bit positions used in `AFE_CONN*` registers.
- Risks: there is no type safety around “which `AFE_CONNx` register bank matches which index”; some names intentionally share numeric values (`I_DL12_CH3`/`I_DL12_CH4` reuse earlier slots), so reviewers must treat them as encoding aliases rather than unique wires.
- Study notes: the split between plain indices and `>= 32` offsets explains why many source files mix `AFE_CONNxx` and `AFE_CONNxx_1` registers for a single logical widget.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-misc-control.c`
- Purpose: adds debug/user controls for the on-chip sine generator.
- Important symbols: enum tables `mt8186_sgen_mode_str`, `mt8186_sgen_rate_str`, `mt8186_sgen_amp_str`; setters `mt8186_sgen_set()`, `mt8186_sgen_rate_set()`, `mt8186_sgen_amplitude_set()`; `mt8186_add_misc_control()` publishes the controls.
- Dependencies: ALSA SOC control APIs, `regmap`, common AFE FE/platform headers, `mt8186-afe-common.h` for `struct mt8186_afe_private`.
- Integration role: exposes component-level controls such as `Audio_SineGen_Switch`, `Audio_SineGen_SampleRate`, and `Audio_SineGen_Amplitude`, plus mute/frequency-divider knobs, for bring-up or diagnostic audio injection.
- Risks: control getters return cached software state, not register reads; `mt8186_sgen_mode_idx` contains `-1` entries that act as disable paths, so table correctness is critical; unsupported “OFF” behavior is encoded by magic constants written to `AFE_SINEGEN_CON2`.
- Study notes: enabling the sine generator asserts `DAC_EN`; disabling it clears `DAC_EN` and forces the loopback-mode field to `0x3f`.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-mt6366-common.c`
- Purpose: shared helper code for MT8186 machine drivers using MT6366/MT6358-family audio setups.
- Important symbols: `mt8186_mt6366_init()` sets MTKAIF protocol 1 on the codec side, stores the choice in `afe_priv`, and syncs DAPM; `mt8186_mt6366_card_set_be_link()` rewrites a BE link’s codec description from a DT node when the link name matches.
- Dependencies: `mt6358.h`, AFE platform helpers, SOC core APIs such as `snd_soc_rtdcom_lookup()` and `snd_soc_of_get_dai_link_codecs()`.
- Integration role: used by the machine driver to avoid duplicating protocol and legacy-DT backend-link wiring logic.
- Risks: MTKAIF protocol is hardcoded to `MT6358_MTKAIF_PROTOCOL_1`; backend link replacement depends on exact `link->name` string matches and a non-null child node.
- Study notes: this file is tiny but important because it is the only visible place where the machine driver and codec protocol state are synchronized.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-mt6366-common.h`
- Purpose: declarations for the shared MT6366 helper routines.
- Important symbols: prototypes for `mt8186_mt6366_init()` and `mt8186_mt6366_card_set_be_link()`.
- Dependencies/integration: included by `mt8186-mt6366.c` and any other MT8186 MT6366-family machine driver that wants the shared helpers.
- Risks: the API surface is minimal, but `char *link_name` is conceptually read-only even though the type is mutable.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-mt6366.c`
- Purpose: top-level MT8186 machine driver supporting several board/audio-codec variants (`rt1019 + rt5682s`, `rt5682s + max98360`, `rt5650`, `da7219 + max98357`) under a single platform driver.
- Important symbols: `struct mt8186_mt6366_rt1019_rt5682s_priv` stores optional DMIC GPIO state; `primary_codec_init()`, `mt8186_headset_codec_init()`, and `mt8186_mt6366_rt1019_rt5682s_hdmi_init()` perform BE-specific setup; `mt8186_da7219_i2s_ops` and `mt8186_rt5682s_i2s_ops` configure codec clocks; `mt8186_sof_dai_link_fixup()` and the large `mt8186_mt6366_rt1019_rt5682s_dai_links[]` table define FE/BE topology; the `*_pdata` blocks bind card variants to OF compatibles.
- Dependencies: multiple codec headers (`da7219`, `mt6358`, `rt5682`), MediaTek common soundcard/SOF helpers, GPIO, jack, PCM parameter, and AFE helper APIs including `mt8186_dai_i2s_set_share()` and `mt8186_afe_gpio_init()`.
- Integration role: this is the board-level composition layer. It reuses CPU DAIs from the MT8186 AFE driver, wires them to specific codecs and jacks, adds DAPM widgets/routes, applies PCM constraints, and registers with `mtk_soundcard_common_probe`.
- Risks: the shared static `snd_soc_dai_link` array is mutated during probe (`ops`, `be_hw_params_fixup`, legacy codec bindings), so per-device configuration is not isolated in this source; legacy probe requires exact DT child-node names (`playback-codecs`, `headset-codec`); several paths depend on exact DAI-link name string comparisons; headset/HDMI clock-sharing setup must succeed before jack initialization.
- Study notes: FE links are mostly dynamic DPCM memifs and hostless streams; BE links cover `ADDA`, `I2S0-3`, HW gain/SRC, `CONNSYS_I2S`, `PCM 1`, `TDM IN`, plus SOF DMAs. Variant selection happens through `of_device_id.data`, not runtime codec probing.

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-reg.h`
- Purpose: central MT8186 audio hardware register map and bitfield definition header.
- Important symbols: thousands of `*_SFT`, `*_MASK_SFT`, and register-offset macros for AFE top control, memifs, I2S, PCM, gains, ASRC, interconnect, IRQs, secure routing, and ETDM/TDM; helper macros such as `ETDM_IN_CON2_MULTI_IP_CH(x)`, `ETDM_IN_CON3_FS(x)`, `ETDM_IN_CON4_FS(x)`; `AFE_MAX_REGISTER` caps the valid register range.
- Dependencies/integration: nearly every `regmap_update_bits()` or `regmap_write()` in the visible MT8186 sources depends on these definitions, typically via `mt8186-afe-common.h`.
- Integration role: this file is the hardware ABI for the entire driver family. It determines how DAI code translates ALSA concepts into register programming.
- Risks: many fields have nearly identical names across register blocks, so cross-using the wrong macro can silently “work” if layouts happen to match; helper macros encode hardware expectations directly, making mistakes hard to catch without silicon behavior; the file is large enough that review coverage is inherently difficult.
- Study notes: the address table also exposes functionality beyond the subset analyzed here, including extra memifs, secure-mask routing, and ETDM output support.

## `sources/bpf-next/sound/soc/mediatek/mt8188/Makefile`
- Purpose: Kbuild manifest for the MT8188 audio drivers.
- Important symbols/configuration: `snd-soc-mt8188-afe-y` lists the platform-driver objects; `obj-$(CONFIG_SND_SOC_MT8188)` builds the aggregate AFE driver; `obj-$(CONFIG_SND_SOC_MT8188_MT6359)` builds the MT6359 machine driver.
- Dependencies/integration: ties the MT8188 source set into kernel builds through Kconfig symbols.
- Integration role: only build-system metadata is visible here; it shows the same MediaTek split between platform AFE objects and machine-driver objects used by the MT8186 code.
- Risks/study notes: this file targets MT8188 rather than MT8186, so it is relevant mainly as repository structure/build context, not as a runtime dependency of the MT8186 sources above.
