## `sources/bpf-next/sound/soc/mediatek/mt8173/mt8173-afe-pcm.c`
- Purpose: MT8173 AFE platform driver. It defines register map metadata, memif/IRQ tables, FE/BE DAI drivers, DAPM graph, runtime PM, clock bring-up, and IRQ dispatch for the SoC audio front end.
- Important symbols/configuration: `mt8173_afe_i2s_rates` and `mt8173_afe_i2s_fs()` map sample rates to hardware codes; `memif_data[]` and `irq_data[]` describe DMA/interrupt plumbing; `mt8173_afe_pcm_dais[]` and `mt8173_afe_hdmi_dais[]` expose DL1/VUL/I2S/HDMI DAIs; `mt8173_afe_runtime_resume/suspend()` own core clock and AFE enable sequencing.
- Dependencies: Uses shared MediaTek AFE helpers from `mtk-base-afe.h`, `mtk-afe-platform-driver.h`, and `mtk-afe-fe-dai.h`; all register IO is via `regmap`; codec/machine drivers bind to DAI names like `"DL1"`, `"VUL"`, `"I2S"`, `"HDMI"`, and `"HDMIO"`.
- Integration role: This is the SoC-side anchor for MT8173 machine drivers. Machine drivers only wire cards and codecs; this file owns DMA engines, clock gates, interconnect switches, HDMI/TDM formatting, and period IRQ handling.
- Risks: `mt8173_afe_i2s_prepare()` ignores return values from `mt8173_afe_dais_set_clks()`, so clock-rate failures can be silently followed by register programming. `irq_data[]` contains two entries with `.id = MT8173_AFE_IRQ_DAI`, suggesting duplicated/misaligned IRQ identity for `DAI`/`MOD_DAI`. Runtime-resume error unwinding is asymmetric and appears to miss some previously enabled clocks on later failures.
- Study notes: The DAPM routes show the minimal MT8173 capture/playback matrix: `DL1 -> O03/O04 -> I2S Playback`, `I2S Capture -> I03/I04/I17/I18 -> VUL`, and a separate HDMI FE/BE path through TDM. HDMI uses 32-bit slot framing even though the FE format advertises `S16_LE`.

## `sources/bpf-next/sound/soc/mediatek/mt8173/mt8173-max98090.c`
- Purpose: MT8173 machine driver for a MAX98090 codec card.
- Important symbols/configuration: `mt8173_max98090_hw_params()` drives codec SYSCLK to `rate * 256`; `mt8173_max98090_init()` creates headset jack objects and delegates mic detect to `max98090_mic_detect()`; `mt8173_max98090_dais[]` defines two DPCM FEs (`DL1`, `VUL`) and one I2S BE (`"Codec"`).
- Dependencies: Depends on MT8173 AFE DAI names from the platform driver and MAX98090 codec support from `../../codecs/max98090.h`.
- Integration role: Binds the generic MT8173 AFE to a specific external codec and exposes board-level widgets/routes such as `"Speaker"`, `"Headphone"`, `"Int Mic"`, and `"Headset Mic"`.
- Risks: The card object and DAI link array are global/static and are mutated in probe by writing `of_node` pointers, so multiple instances would share mutable state. Probe trusts DT phandles heavily; missing `mediatek,platform` or `mediatek,audio-codec` aborts card registration.
- Study notes: Simple DPCM split: FE links are dynamic and dummy-routed, while the BE carries actual I2S format policy (`I2S | NB_NF | CBC_CFC`).

## `sources/bpf-next/sound/soc/mediatek/mt8173/mt8173-rt5650-rt5514.c`
- Purpose: MT8173 machine driver for a dual-codec design using RT5650 and RT5514.
- Important symbols/configuration: `MCLK_FOR_CODECS` is fixed at 12.288 MHz; `mt8173_rt5650_rt5514_hw_params()` programs each codec PLL to `rate * 512` and SYSCLK from that PLL; `mt8173_rt5650_rt5514_init()` enables RT5645 ASRC and headset jack detection.
- Dependencies: Uses RT5645 codec helpers from `../../codecs/rt5645.h`; relies on MT8173 AFE DAI names `"DL1"`, `"VUL"`, and `"I2S"`.
- Integration role: Declares FE playback/capture links and one BE I2S link carrying two codec DAIs (`rt5645-aif1`, `rt5514-aif1`). `codec_conf` adds `"Sub"` name prefixing for the second codec.
- Risks: Like other machine drivers here, the global card/DAI-link objects are mutated per probe. Probe only `of_node_put()`s the platform node; parsed codec phandles are assigned into persistent link state without local release, which is normal for card lifetime but worth tracking when auditing reference handling.
- Study notes: This board keeps routing simple: RT5650 handles speakers/headset, RT5514 is the `"Sub"` capture path via prefixed widgets such as `"Sub DMIC1L/R"`.

## `sources/bpf-next/sound/soc/mediatek/mt8173/mt8173-rt5650-rt5676.c`
- Purpose: MT8173 machine driver for RT5650 plus RT5676, including HDMI and an inter-codec link.
- Important symbols/configuration: `mt8173_rt5650_rt5676_init()` configures ASRC on both codecs and enables headset jack detection on the RT5650 side; `mt8173_rt5650_rt5676_dais[]` adds FE HDMI, BE HDMI (`"HDMIO"` to `"i2s-hifi"`), and an intercodec BE using `rt5677-aif2`.
- Dependencies: Uses RT5645 and RT5677 helper APIs; relies on MT8173 AFE DAIs `"DL1"`, `"VUL"`, `"HDMI"`, `"I2S"`, and `"HDMIO"`.
- Integration role: This card is broader than the other MT8173 boards: it wires analog headset/speaker, HDMI playback, and a dedicated RT5676<->RT5650 internal serial path where RT5676 is master.
- Risks: Probe mutates global link state and installs codec phandles into multiple BE definitions. The intercodec topology is DT-fragile because `mediatek,audio-codec` indices 0/1/2 must match RT5650, RT5676, and HDMI codec order exactly.
- Study notes: DAPM routes reveal the board intent: `"Sub AIF2TX"` feeds speaker/headphone paths into RT5650, and `"Sub AIF2RX"` returns headset-mic data toward RT5676.

## `sources/bpf-next/sound/soc/mediatek/mt8173/mt8173-rt5650.c`
- Purpose: MT8173 machine driver for a single RT5650 codec plus optional HDMI.
- Important symbols/configuration: `mt8173_rt5650_platform_data` stores whether codec PLL input is external 12.288 MHz or MT8173-generated `rate * 256`; `mt8173_rt5650_init()` selects RT5645 ASRC source based on which capture DAI is present; `mt8173_rt5650_hdmi_init()` exposes an HDMI jack.
- Dependencies: Depends on RT5645 codec helpers and MT8173 AFE DAIs `"DL1"`, `"VUL"`, `"HDMI"`, `"I2S"`, `"HDMIO"`.
- Integration role: Builds a card with playback FE, capture FE, optional HDMI FE, one BE to the RT5650, and one BE to HDMI codec `i2s-hifi`.
- Risks: The `mediatek,mclk` property is read directly into the global static `mt8173_rt5650_priv`, so multiple cards would share the last-probed setting. Probe can swap the capture-side codec DAI name from a `codec-capture` child node, making routing highly DT-dependent.
- Study notes: The dual-codec entry in `SND_SOC_DAILINK_DEFS(codec, ...)` uses the same codec node twice but allows a different capture DAI name; that is the key customization point for boards wiring capture over `aif2`.

## `sources/bpf-next/sound/soc/mediatek/mt8183/Makefile`
- Purpose: Kbuild manifest for MT8183 audio support.
- Important symbols/configuration: `snd-soc-mt8183-afe-y` aggregates the core platform driver, clock control, and per-DAI blocks (`i2s`, `tdm`, `pcm`, `hostless`, `adda`). Separate machine drivers are gated by `CONFIG_SND_SOC_MT8183_*`.
- Dependencies: Builds on the standard ALSA SoC Kbuild pattern where one platform object is shared by multiple board cards.
- Integration role: Shows the architectural split for MT8183: one reusable AFE core plus board-specific cards (`mt6358/ts3a227/max98357` and `da7219/max98357` families).
- Risks: None in logic; the main value is identifying compilation units and config names for follow-up study.
- Study notes: This file is the quickest index to the MT8183 source subset.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-clk.c`
- Purpose: Clock-control implementation for MT8183 AFE, including top-level audio clocks, APLL management, and per-port MCLK/BCLK dividers.
- Important symbols/configuration: `aud_clks[]` maps local enum IDs to clock names from DT/CCF; `mt8183_afe_enable_clock()` enables infra/audio muxes and I2S BCLK switch clocks; `mt8183_apll1_enable()/apll2_enable()` program tuner registers and `AFE_HD_ENGEN_ENABLE`; `mck_div[]` maps logical MCK IDs to mux/divider clocks.
- Dependencies: Uses `struct mt8183_afe_private` from `mt8183-afe-common.h`, register definitions from `mt8183-reg.h`, and shared `mtk_base_afe`.
- Integration role: Called by runtime PM and by I2S/TDM DAPM events. It is the sole layer translating audio-rate needs into CCF parent selection and divider programming.
- Risks: `mt8183_apll1_enable()` and `mt8183_apll2_enable()` ignore the return value of `apll1_mux_setting()/apll2_mux_setting()`, so mux-setup failures do not stop later tuner programming. `mt8183_get_apll_by_name()` treats any non-`"APLL1"` string as APLL2, which hides bad inputs.
- Study notes: Rate family selection is simple: multiples of 8 kHz use APLL2 (196.608 MHz), others use APLL1 (180.6336 MHz). `MT8183_I2S5_MCK` is explicitly unsupported in `mt8183_mck_enable()/disable()`.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-clk.h`
- Purpose: Public clock-control interface for MT8183 audio code.
- Important symbols/configuration: Defines APLL names (`APLL1_W_NAME`, `APLL2_W_NAME`), APLL IDs, and prototypes for init, global clock enable/disable, APLL enable/disable, APLL selection helpers, and MCK control.
- Dependencies: Forward-declares `struct mtk_base_afe`; consumed by I2S, TDM, and core PCM files.
- Integration role: The stable interface between AFE runtime PM / DAIs and the clock implementation.
- Risks: `mt8183_afe_disable_clock()` is declared returning `int`, but callers mostly treat it as a side-effect API.
- Study notes: The widget-name constants in this header are semantically important because DAPM route callbacks compare source widget names against `"APLL1"`/`"APLL2"`.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-common.h`
- Purpose: Shared MT8183 audio definitions: memif IDs, DAI IDs, IRQ IDs, protocol enums, MCK IDs, and the per-device private state layout.
- Important symbols/configuration: `struct mt8183_afe_private` holds clock handles, DAI-private pointers, MTKAIF calibration/protocol fields, and cached MCK rates. Enum ordering is used heavily by memif/DAI/IRQ tables in other files.
- Dependencies: Includes `mtk-base-afe.h` and Linux/ASoC core headers; shared across every MT8183 audio compilation unit.
- Integration role: This is the central contract tying together the platform driver, DAI blocks, and machine drivers.
- Risks: Because `dai_priv[]` is a typeless `void *` array indexed by DAI IDs, mismatched casting or enum drift would be hard to catch at compile time.
- Study notes: `MT8183_DAI_ADDA` starts immediately after `MT8183_MEMIF_NUM`, so memif IDs and DAI IDs intentionally share one numeric space.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-pcm.c`
- Purpose: Core MT8183 AFE platform driver. It owns rate-code transforms, memif/IRQ descriptors, DAI aggregation, regmap attachment, runtime PM, IRQ handling, and component registration.
- Important symbols/configuration: `mt8183_general_rate_transform()` and `mt8183_rate_transform()` map ALSA rates to hardware fields; `memif_data[]` and `irq_data[]` are generated with macros from register metadata; `dai_register_cbs[]` composes sub-DAI blocks into one component via `mtk_afe_combine_sub_dai()`.
- Dependencies: Uses parent syscon regmap, reset control `"audiosys"`, shared AFE helpers, and local DAI registration functions from `mt8183-afe-common.h`.
- Integration role: This is the MT8183 SoC-side implementation consumed by all MT8183 machine drivers. It exposes FE DAIs like `"DL1"`/`"UL1"`/`"HDMI"` and then combines the sub-DAI drivers for ADDA, I2S, PCM, TDM, and hostless paths.
- Risks: `pm_runtime_get_sync()` during probe is not checked before `regmap_reinit_cache()`. `mt8183_memif_widgets` define mixer controls for some sources that have no corresponding DAPM routes in this file, so parts of the visible control surface may be unroutable without external routes. The regmap volatility list is massive and hand-maintained, so stale register ranges would be easy to introduce.
- Study notes: Probe sequence matters: clocks are initialized first, then the parent syscon regmap is attached and reset, then regcache defaults are captured while runtime PM is force-bypassed, then sub-DAIs are registered and collapsed into one component.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-da7219-max98357.c`
- Purpose: MT8183 machine-driver family for boards using DA7219 headset codec plus either MAX98357A, RT1015, or RT1015P speaker paths, with optional HDMI.
- Important symbols/configuration: `mt8183_da7219_dai_links[]` defines a large DPCM graph of FE playback/capture streams and BE links for ADDA, PCM, BT SCO, DA7219, amplifier path, I2S5, and TDM; startup ops constrain FE formats/rates; BE fixups force I2S widths (`S32_LE` or `S24_LE`) independent of FE format.
- Dependencies: Depends on DA7219/RT1015 codec APIs, `mt8183_dai_i2s_set_share()` from the SoC layer, and the MT8183 AFE DAI names such as `"I2S2"`, `"I2S3"`, `"TDM"`, `"DL1"`, `"UL1"`.
- Integration role: Selects one of three static `snd_soc_card` templates via `of_match_table`, then rewrites the shared `"I2S3"` BE link to match the selected amplifier topology and optionally enables the HDMI TDM BE.
- Risks: The global `mt8183_da7219_dai_links[]` array is mutated in probe, so multiple card instances would share mutable state. The `"TDM"` BE is present but starts with `.ignore = 1`; HDMI only exists if `mediatek,hdmi-codec` resolves correctly.
- Study notes: The board uses shared clocks intentionally: `mt8183_da7219_init()` links `"I2S2"` and `"I2S3"` clocks, while `mt8183_bt_init()` links `"I2S5"` and `"I2S0"` for BT SCO.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-adda.c`
- Purpose: MT8183 ADDA DAI block, covering analog playback/capture routing, MTKAIF protocol setup, DMIC control, and UL/DL register programming.
- Important symbols/configuration: `mtk_dai_adda_driver[]` exposes `"ADDA"` playback/capture DAI; `mtk_adda_controls[]` adds the `MTKAIF_DMIC` user control; `mtk_dai_adda_hw_params()` programs `AFE_ADDA_DL_SRC2_*`, `AFE_ADDA_UL_SRC_CON0`, predistortion, IIR coefficients, and SDM gain; `set_mtkaif_rx()` selects MTKAIF protocol-specific pad/RX delay configuration.
- Dependencies: Uses `mtk-dai-adda-common.h` rate helpers, `mt8183-interconnection.h` input IDs, and MTKAIF calibration fields stored in `mt8183_afe_private`.
- Integration role: Supplies the analog codec-facing DAI and the DAPM supplies (`"ADDA Enable"`, `"ADDA Playback Enable"`, `"ADDA Capture Enable"`) that other blocks route through.
- Risks: `mtk_adda_ul_event()` contains several `regmap_update_bits()` calls with a zero mask, which are no-ops and look like programming bugs for DMIC setup. `set_mtkaif_rx()` trusts `mtkaif_phase_cycle[]` values from elsewhere without local validation.
- Study notes: Capture/post-power-down deliberately sleeps about one sample period at 8 kHz before AFE off, which is a small but explicit hardware timing requirement.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-hostless.c`
- Purpose: Hostless internal-audio DAI block for loopback and speech paths without CPU PCM clients.
- Important symbols/configuration: `mtk_dai_hostless_driver[]` exposes `"Hostless LPBK DAI"` and `"Hostless Speech DAI"`; `mtk_dai_hostless_routes[]` directly connect ADDA and PCM internal widgets.
- Dependencies: Relies entirely on pre-existing AFE DAPM widgets like `"ADDA_DL_CH1"`, `"PCM 1 Capture"`, and `"ADDA Capture"`.
- Integration role: Adds board-internal audio routes for modem/speech and loopback use cases while reusing the platform hardware caps from `afe->mtk_afe_hardware`.
- Risks: No per-link hardware programming exists here; correctness depends on other DAIs already establishing the underlying clocks and register modes.
- Study notes: Startup simply binds generic AFE runtime hardware params, which is a common pattern for hostless DAIs.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-i2s.c`
- Purpose: MT8183 I2S DAI block, including per-port configuration, low-jitter control, MCLK routing, and shared-clock relationships across I2S ports.
- Important symbols/configuration: `struct mtk_afe_i2s_priv` caches rate, low-jitter setting, MCLK choice, shared-port linkage, and left-justified/I2S format; `mtk_dai_i2s_config()` writes `AFE_I2S_CON*`; `mt8183_dai_i2s_set_share()` links one port to another for clock sharing; DAPM widgets/supplies model enable bits, HD mode, MCLK gates, and APLL dependencies.
- Dependencies: Uses `mt8183-afe-clk.h` for APLL/MCLK control, `mt8183-interconnection.h` for mixer inputs, and `mt8183-afe-common.h` for per-device private storage.
- Integration role: This is the programmable digital serial layer used by machine-driver BE links such as `"I2S0"` through `"I2S5"`. Machine drivers call `set_fmt`, `set_sysclk`, and `mt8183_dai_i2s_set_share()` to tailor board behavior.
- Risks: `mtk_dai_i2s_config()` recurses into the shared I2S partner without cycle protection, so an accidental circular share definition would recurse indefinitely. `mtk_dai_i2s_set_sysclk()` only propagates cached MCLK data when `share_i2s_id > 0`, so a theoretical share sourced from `I2S0` would not propagate. `mtk_dai_i2s_set_fmt()` assumes `dai_priv[dai->id]` is valid once ID is accepted.
- Study notes: Low-jitter is exposed as user-visible enum controls (`I2Sx_HD_Mux`) and implemented through DAPM conditional routes to APLL widgets rather than direct per-stream imperative enable calls.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-pcm.c`
- Purpose: PCM interface DAI block for modem-style serial links `"PCM 1"` and `"PCM 2"`.
- Important symbols/configuration: `mtk_dai_pcm_hw_params()` builds packed control words for `PCM_INTF_CON1` and `PCM2_INTF_CON`, selecting slave mode, PCM mode B, dual-mic TX, AFIFO path, and rate code; DAPM widgets expose playback mixers and modem-facing inputs/outputs (`"MD1_TO_AFE"`, `"AFE_TO_MD2"`).
- Dependencies: Uses `mt8183_rate_transform()` from the AFE core and interconnection IDs from `mt8183-interconnection.h`.
- Integration role: Provides the PCM BE DAIs consumed by hostless speech routes and by machine-driver links named `"PCM 1"`/`"PCM 2"`.
- Risks: Configuration is largely hardcoded; only sample rate is varied. If a board needs different clock polarity, master/slave mode, or PCM mode, this file has no runtime policy hook beyond hardcoded register composition.
- Study notes: `p->active || c->active` short-circuits reprogramming when either side is already active, preventing mid-stream register changes.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-tdm.c`
- Purpose: MT8183 TDM/HDMI playback DAI block, including HDMI channel muxing, TDM framing, and MCLK/BCLK control.
- Important symbols/configuration: `struct mtk_afe_tdm_priv` caches TDM mode, inversion flags, MCLK/BCLK IDs and rates; `mtk_dai_tdm_hw_params()` computes MCLK/BCLK, programs `AFE_TDM_CON1/2` and `AFE_HDMI_OUT_CON0`; `hdmi_ch*_mux_control` exposes per-output channel remapping on `AFE_HDMI_CONN0`.
- Dependencies: Uses APLL/MCK services from `mt8183-afe-clk.h`, format helpers from ALSA PCM params, and register definitions in `mt8183-reg.h`.
- Integration role: This is the SoC-side BE for HDMI or external TDM sinks. Machine drivers bind their `"TDM"` BE links here and may additionally supply an HDMI codec.
- Risks: `mtk_dai_tdm_hw_params()` only sets the BCK inversion bit when inversion is requested; it does not explicitly clear it for non-inverted streams, so stale state may persist across sessions. `get_tdm_ch_per_sdata()` silently forces 2-channel-per-sdata in I2S mode and channel-group rounding in TDM mode.
- Study notes: The DAPM route model is rich: TDM output depends on HDMI channel mux widgets, `aud_tdm_clk`, `TDM_BCK`, `TDM_MCK`, and then the chosen APLL, making clock dependencies visible in power graphs.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-interconnection.h`
- Purpose: Symbolic IDs for MT8183 audio interconnect inputs.
- Important symbols/configuration: Defines small integer selectors like `I_ADDA_UL_CH1`, `I_DL1_CH1`, `I_PCM_1_CAP_CH2`, and `I_I2S2_CH2`.
- Dependencies: Consumed by ADDA, memif, I2S, and PCM DAPM mixer definitions.
- Integration role: Keeps mixer-control declarations readable by replacing raw connection bit positions with stable symbolic names.
- Risks: These numeric IDs are hard ABI between source and register layout; any mismatch with hardware docs or `mt8183-reg.h` would silently misroute audio.
- Study notes: The file is intentionally tiny but central to understanding all `SOC_DAPM_SINGLE_AUTODISABLE(..., AFE_CONN*, <ID>, ...)` wiring.

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-mt6358-ts3a227-max98357.c`
- Purpose: MT8183 machine-driver family for MT6358 plus optional TS3A227E headset detection, MAX98357/RT1015/RT1015P speaker paths, optional HDMI, and optional wake-on-voice endpoint.
- Important symbols/configuration: `mt8183_mt6358_ts3a227_dai_links[]` defines FE playback/capture, HDMI FE, optional `"Wake on Voice"` link, and BE links for ADDA/PCM/I2S/TDM; per-compatible probe logic rewrites the shared `"I2S3"` link for the chosen amplifier topology and may switch some links to left-justified mode for the `max98357b` variant.
- Dependencies: Uses TS3A227E jack-detect API, optional RT1015 codec APIs, MT8183 SoC I2S share helper, and DT pinctrl states `"default"`, `"aud_tdm_out_on"`, `"aud_tdm_out_off"`, and `"wov"`.
- Integration role: This is the most board-specific MT8183 card in the subset. It layers headset detection, pinmux choreography, HDMI jack exposure, amplifier selection, and optional EC-based wake-on-voice over the shared AFE platform.
- Risks: Like the DA7219 family, it mutates global static DAI-link arrays and card templates during probe. The optional wake-on-voice link rewires CPU/codec/platform endpoints all to the same `ec_codec` node, so DT errors here can produce a structurally valid but nonsensical DAI link.
- Study notes: Probe tolerates a missing headset codec by simply not attaching the aux device, but HDMI and WOV remain strictly phandle-driven feature toggles.
