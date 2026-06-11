# Research: sources/bpf-next/sound/soc/codecs/wcd934x.c

Source group: `group-004328-ed6aac7f4c42`
Grouped report: `Docs/researches/groups/group-004328-ed6aac7f4c42_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd934x.c`
Purpose: full ALSA SoC codec driver for WCD934x/Tavil-class hardware. It binds the codec into Linux as a platform driver, exposes DAIs/controls/DAPM graph, manages Slimbus stream setup, clocking, micbias/MBHC headset detection, companders/IIR filters, and analog power sequencing.

Important symbols/configuration:
- Stream/rate definitions:
  - `WCD934X_RATES_MASK`, `WCD934X_FRAC_RATES_MASK`, `WCD934X_FORMATS_S16_S24_LE`.
  - `sr_val_tbl[]` maps PCM sample rates to codec register encodings.
- Core device state: `struct wcd934x_codec` holds regmaps, external clock, Slimbus devices, DAI channel state, micbias refcounts, MBHC state, compander state, and sysclk usage refcount.
- Slimbus channel model:
  - `struct wcd934x_slim_ch`, static `wcd934x_tx_chs[]`/`wcd934x_rx_chs[]`.
  - `wcd934x_slim_set_hw_params()`, `wcd934x_hw_params()`, `wcd934x_trigger()`, `set/get_channel_map()` wire ALSA DAIs to Slimbus ports/runtime.
- Clock/power sequencing:
  - `__wcd934x_cdc_mclk_enable()`, `wcd934x_enable_ana_bias_and_sysclk()`, `wcd934x_swrm_clock()`, `wcd934x_register_mclk_output()`.
  - Uses explicit hardware delays around bias precharge, MCLK enable, PA shutdown, efuse sensing.
- Version/efuse init:
  - `wcd934x_enable_efuse_sensing()`, `wcd934x_get_version()` derive coarse codec version from chip ID + efuse feature bits.
- MBHC/headset support:
  - `wcd_mbhc_fields[]` maps MBHC framework fields to concrete registers.
  - `mbhc_cb` supplies callbacks for bias, pull-ups, impedance detection, micbias control, ground detect.
  - `wcd934x_wcd_mbhc_calc_impedance()` is the most hardware-specific routine: multi-ramp impedance measurement, qfuse calibration, mono/stereo detection.
- Large control/routing surface:
  - Hundreds of `soc_enum`, `snd_kcontrol_new`, `snd_soc_dapm_widget`, and `snd_soc_dapm_route` objects construct the playback/capture graph.
  - Macro generators such as `WCD934X_INTERPOLATOR_PATH`, `WCD934X_ADC_MUX`, `WCD934X_IIR_INP_MUX`, `WCD934X_SLIM_RX_AIF_PATH`, `WCD934X_SLIM_TX_AIF_PATH` reduce boilerplate but hide graph size.
- Custom feature handlers:
  - IIR coefficient byte controls (`get_iir_band_coeff`, `set_iir_band_coeff`, `wcd934x_put/get_iir_band_audio_mixer`).
  - Compander enable bookkeeping (`wcd934x_compander_set`).
  - DMIC clock selection from active routing and sample rate (`wcd934x_get_dmic_sample_rate`, `wcd934x_get_dmic_clk_val`, `wcd934x_codec_enable_dmic`).

Dependencies/integration role:
- Heavy kernel/ASoC integration: `regmap`, `slimbus`, common clock framework, DAPM, mixer control APIs, platform driver core.
- Pulls in Qualcomm helpers from `wcd-clsh-v2.h`, `wcd-common.h`, `wcd-mbhc-v2.h`, plus register definitions from `<linux/mfd/wcd934x/registers.h>`.
- Acts as the codec-facing half above an MFD parent (`struct wcd934x_ddata` from parent driver), using parent-provided `regmap`, `extclk`, IRQ domain, and Slimbus device.

Risks:
- Power/clock sequencing is fragile and timing-sensitive; many `usleep_range()` calls encode undocumented hardware requirements.
- Refcounted resources (`sysclk_users`, `micb_ref[]`, `pullup_ref[]`, DMIC clock counters) assume balanced call paths; underflow/imbalance would be hard to debug.
- Routing state is maintained through linked lists in `slim_rx_mux_put()`/`slim_tx_mixer_put()`; stale list membership or conflicting port assignment can desynchronize software routing from hardware state.
- Large macro-generated DAPM graph and many duplicated enums make auditing register/bit correctness difficult.
- The driver mixes policy and hardware programming tightly; e.g. unsupported-rate checks for specific interpolators are embedded in rate-setting functions.
- No tests are visible in the prompt; correctness relies on hardware behavior and subsystem integration.

Study notes:
- Best reading order: probe/init path (`wcd934x_codec_probe` → `wcd934x_comp_probe`), then clock/bias helpers, then Slimbus hw_params/trigger path, then MBHC, then DAPM event handlers.
- Many register names are not defined in this file; keep `<linux/mfd/wcd934x/registers.h>` open when studying exact bit behavior.
- The most behavior-dense areas are MBHC impedance measurement, interpolator/decimator rate propagation, and DAPM event callbacks for headphone/speaker bring-up.
