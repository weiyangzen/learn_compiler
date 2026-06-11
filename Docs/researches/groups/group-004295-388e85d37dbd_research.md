## `sources/bpf-next/sound/soc/codecs/ml26124.c`
- Purpose: ALSA SoC codec driver for the LAPIS ML26124 over I2C/regmap. It exposes mixer controls, DAPM power graph, one DAI (`ml26124-hifi`), clock/PLL programming, and bias/power sequencing.
- Important symbols/configuration: `struct ml26124_priv` stores `mclk`, selected clock source, `regmap`, last `rate`, and a single `substream` pointer. `coeff_div[]` is the only visible PLL table and only covers `12288000` MCLK with `16/32/48 kHz`. `ml26124_reg[]` defines the regcache defaults. Supported PCM caps are limited to `16/32/48 kHz` and `U8/S16_LE/S32_LE`.
- Integration role: `ml26124_hw_params()` programs sample-rate and PLL registers; `ml26124_set_dai_fmt()` only accepts I2S with normal bit/frame polarity; `ml26124_set_dai_sysclk()` records whether the machine driver uses PLL output or MCLKI; `ml26124_set_bias_level()` handles VMID and speaker-amp bias sequencing; `ml26124_i2c_probe()` binds regmap and registers the component/DAI.
- Dependencies: Linux ASoC core (`snd_soc_component_*`, DAPM widgets/routes, controls), regmap, I2C, and register definitions from `ml26124.h`.
- Risks: `ML26124_NUM_REGISTER` is `212` (`0xd4`) but the defaults table includes register `0xe8`, so regmap range/default coverage appears inconsistent. `ml26124_mute()` uses `priv->substream->stream`; because `priv->substream` is a single shared pointer set in `hw_params()`, simultaneous capture/playback could target the wrong run bit. Clock support is very narrow: unsupported MCLK/rate combinations fail or only log errors.
- Study notes: The DAPM graph is small and readable: input path is `MIN -> PGA -> Input Mux -> ADC`; output path is `DAC/LIN -> Output Mixer -> SPOUT/LOUT`. `probe()` only does a software reset; most behavior comes from cached defaults plus runtime DAPM/control writes.

## `sources/bpf-next/sound/soc/codecs/ml26124.h`
- Purpose: Register map and bit/mask header for the ML26124 codec driver.
- Important symbols/configuration: It defines the register addresses used by the C driver, bit masks (`ML26124_R*_MASK`), power/clock bits like `ML26124_MCLKEN`, `ML26124_PLLEN`, output-stage presets (`ML26124_BLT_ALL_ON`, `ML26124_BLT_PREAMP_ON`), and clock-source enums.
- Integration role: `ml26124.c` relies on these names for all register programming, control definitions, and bias logic.
- Dependencies: Generic kernel bit helpers (`BIT`, `GENMASK` indirectly through includes in the C file).
- Risks: There are two different clock-selection schemes in this header: machine-driver constants (`ML26124_USE_PLL`, `ML26124_USE_MCLKI_256FS`, etc.) and the later enum `ml26124_clk_in` (`ML26124_USE_PLLOUT`, `ML26124_USE_MCLKI`). The C file uses the enum, not the 256/512/1024FS constants, which is easy to misuse. Several names have spelling inconsistencies (`SMPLING`, `BOST`, `BRAND`, `TIMOUT`); harmless at compile time but harder to audit.
- Study notes: This file is purely ABI/bitfield scaffolding; the real behavior comes from how `ml26124.c` combines these fields.

## `sources/bpf-next/sound/soc/codecs/msm8916-wcd-analog.c`
- Purpose: Qualcomm PM8916 analog codec block driver. It manages analog playback/capture paths, MICBIAS, speaker/ear/headphone power sequences, MBHC headset/button detection, and exposes analog-side DAIs/DAPM controls.
- Important symbols/configuration: `struct pm8916_wcd_analog_priv` carries regulators, jack state, MBHC thresholds, micbias cap modes, and voltage settings parsed from DT. `wcd_reg_defaults_2_0[]` seeds hardware defaults at probe. DAPM event handlers (`pm8916_wcd_analog_enable_adc`, `_enable_spk_pa`, `_enable_ear_pa`, micbias helpers) contain most of the analog bring-up/tear-down sequencing.
- Integration role: This is the analog half of the PM8916 codec. It registers two DAIs (`pdm_rx`, `pdm_tx`) and a large DAPM graph connecting AMIC inputs and analog outputs to the digital codec-side PDM endpoints (`PDM_RX*`, `PDM_TX`). MBHC IRQ handlers report `snd_soc_jack` headset and button events to the system.
- Dependencies: ASoC core/DAPM/jack reporting, regulator bulk APIs, DT properties, platform IRQs, and a regmap supplied by the parent PMIC device.
- Risks: MBHC behavior depends heavily on DT threshold arrays (`qcom,mbhc-vthreshold-low/high`); missing properties silently disable button detection. Button/type detection is stateful (`mbhc_btn0_released`, `detect_accessory_type`) and timing-sensitive. The driver applies many magic delays and literal register values, so regressions are likely if sequencing changes. It writes `CDC_D/A_*` registers directly without local abstractions, which makes subtype/version deltas hard to reason about.
- Study notes: The audio map shows the contract with the digital block clearly: analog outputs consume `PDM_RX1/2/3`, while analog ADCs feed `PDM_TX`. DT parsing is worth reading alongside DAPM events because it materially changes micbias and jack-detect behavior.

## `sources/bpf-next/sound/soc/codecs/msm8916-wcd-digital.c`
- Purpose: Qualcomm MSM8916 digital codec block driver. It owns LPASS codec MMIO registers, I2S/PDM clocking, RX/TX routing, digital gain/mute/HPF/DC-blocker controls, and programmable IIR filter coefficient access.
- Important symbols/configuration: Large register map for LPASS CDC MMIO. `struct msm8916_wcd_digital_priv` stores `ahbclk` and `mclk`. `WCD_IIR_FILTER_CTL` plus `wcd_iir_filter_ctl` expose five-band coefficient blobs for two IIR engines. DAPM event handlers manage interpolator/decimator resets and DMIC clock selection.
- Integration role: This is the digital half paired with the analog PM8916 codec. It registers playback/capture DAIs (`msm8916_wcd_digital_i2s_rx1`, `...tx1`), routes host-side AIF streams into internal PDM-style signals (`PDM_RX*`, `LPASS_PDM_TX`), and provides DSP-ish controls used by userspace mixers.
- Dependencies: ASoC, MMIO regmap, clocks (`ahbix-clk`, `mclk`), DT-compatible platform binding, and parent wiring to the analog codec via DAPM endpoint names.
- Risks: The IIR coefficient access path is low-level and easy to misuse; it depends on manual address writes and reserved-bit masking. `component_set_sysclk()` only forwards the requested frequency to `clk_set_rate(mclk)` and does not validate the resulting supported rate beyond `startup()`, which only recognizes `12.288 MHz` and `9.6 MHz`. The driver assumes stable naming conventions in DAPM widgets (`DMIC1`/`DMIC2`) and parses the digit from the widget name.
- Study notes: The internal signal model is important: host I2S feeds `RX* MIX` -> interpolators -> `PDM_RX*`; capture goes `ADC/DMIC -> DEC* -> CIC* -> I2S TX*`. The file is a good example of ASoC DAPM being used as a DSP/routing graph, not just analog power control.

## `sources/bpf-next/sound/soc/codecs/mt6351.c`
- Purpose: MediaTek MT6351 PMIC audio codec driver covering analog downlink/uplink paths, clock/power supplies, PGA gain, muxing, sine generator paths, and pop-noise-sensitive headphone/receiver/lineout sequencing.
- Important symbols/configuration: `struct mt6351_priv` stores playback/capture rates, cached analog gains, and a headphone enable reference count. `get_play_reg_val()` and `get_cap_reg_val()` translate PCM rates into PMIC interface values. Many DAPM events (`mt_hp_event`, `mt_aif_in_event`, `mt_aif_out_event`, PGA/micbias helpers) encode hardware sequencing.
- Integration role: It registers a single AIF DAI (`mt6351-snd-codec-aif1`) with wide playback/capture format support. DAPM routes map `AIF_RX` into DACL/DACR and analog outputs, and `AIN*`/PGAs/ADCs back into `AIF1TX`.
- Dependencies: ASoC core, regmap from the parent PMIC, and register definitions from `mt6351.h`.
- Risks: This file is sequencing-heavy and uses many raw register values instead of symbolic field assembly, especially in `mt_hp_event()` and `mt_aif_in_event()`. `hp_en_counter` protects shared headphone state, but misbalanced DAPM paths could leave it inconsistent. Sample-rate programming is deferred to DAPM power-up paths rather than `hw_params()`, so debugging rate issues requires following both PCM setup and widget activation.
- Study notes: The driver splits behavior cleanly into digital supply widgets, analog supply widgets, muxes, and event-driven ramps. The headphone path is the most delicate area: it snapshots target gain, ramps to safe values, toggles de-osc/precharge/ZCD, then restores gain.

## `sources/bpf-next/sound/soc/codecs/mt6351.h`
- Purpose: Address and bitfield header for the MT6351 codec driver.
- Important symbols/configuration: Defines the PMIC AFE/audio analog register map, ZCD registers, LDO control registers, and the analog encode/decode register blocks. The C file uses these constants as direct register targets for `regmap_update_bits()` and `regmap_write()`.
- Integration role: Serves as the only visible hardware ABI description for `mt6351.c`.
- Dependencies: None beyond the C file including it.
- Risks: This header is intentionally low-level and sparse on semantic grouping; most fields are single-purpose numeric constants with little type safety. Because the C driver also uses many literal masks/values, not every encoded meaning is reflected here.
- Study notes: The register layout shows the codec is PMIC-integrated rather than standalone: mixed base regions for AFE, top clock, ZCD, LDO, and analog encoder/decoder controls.

## `sources/bpf-next/sound/soc/codecs/mt6357.c`
- Purpose: MediaTek MT6357 ALSA SoC codec driver for a newer PMIC-integrated codec. It handles GPIO muxing for audio pins, detailed analog playback ramps, capture mode selection (ACC/DCC/DMIC/loopback/sine-gen), DT-configured micbias voltages, and DAPM-controlled power trees.
- Important symbols/configuration: `struct mt6357_priv` stores `regmap`, device pointer, optional headphone pull-down requirement, and active headphone channel count. Helper families include GPIO mode switching (`set_playback_gpio`, `set_capture_gpio`), multi-step volume/stage ramps, capture-mode setup (`mt6357_set_dmic`, `mt6357_set_amic`, `mt6357_set_loopback`, `mt6357_set_ul_sine_gen`), and downlink sequencing (`configure_downlinks`).
- Integration role: Registers one DAI (`mt6357-snd-codec-aif1`) with broad playback/capture rate/format support. The DAPM graph ties PMIC supplies and analog outputs to the digital AIF streams `MT6357 Playback`/`Capture`, and exposes a more flexible uplink-mode mux than MT6351.
- Dependencies: ASoC, `mt6397` core for regmap access, regulator API (`vaud28`), DT properties on the parent node, and constants from `mt6357.h`.
- Risks: The driver depends on lengthy hand-coded analog ramp sequences; correctness is timing-sensitive and tied to magic delays. `hp_channel_number` is used as a shared reference count for left/right headphone mux events, so route imbalance can affect teardown. DT parsing only validates micbias voltages by lookup and silently falls back to index 0 when a property is missing or unsupported.
- Study notes: Compared with `mt6351.c`, this driver externalizes more policy into helpers and DT. The microphone path is especially worth tracing through `Mic Type Mux`, because the selected mode changes not just routing but the entire analog/digital preparation sequence.

## `sources/bpf-next/sound/soc/codecs/mt6357.h`
- Purpose: Register/bitfield header for the MT6357 codec driver.
- Important symbols/configuration: Defines GPIO direction/mode programming, AFE/audio-top bits, DCCLK and pad FIFO controls, analog encode/decode fields, ZCD gain encodings, supported PCM format/rate macros, and the private `struct mt6357_priv`.
- Integration role: `mt6357.c` uses this header pervasively for readable bitfield programming, especially in the GPIO/audio-top/downlink ramp helpers.
- Dependencies: Linux type helpers and PCM format/rate macros via included headers in the C file.
- Risks: The header exposes a very large hardware surface, and some multi-bit masks are paired with both shifted and unshifted naming variants (`*_MASK_NOSFT`, `*_SFT`), which is easy to misuse. Capture/playback behavior depends on these definitions being exact because the implementation uses aggressive `regmap_update_bits()` sequencing.
- Study notes: This file gives a good architectural map of the codec: separate GPIO mux blocks, AFE digital core, analog encoder/decoder blocks, gain tables, and PMIC clock/NCP support.
