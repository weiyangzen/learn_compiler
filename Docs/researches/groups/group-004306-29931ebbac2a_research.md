## `sources/bpf-next/sound/soc/codecs/rt5616.h`
- Purpose: pure register/bitfield header for the RT5616 ALSA SoC codec. It defines the codec ABI seen by the driver: top-level register addresses, private-register indices, masks/shifts, and small enums for clock/PLL/AIF selection.
- Important symbols: register map blocks are grouped by function (`RT5616_HP_VOL`, `RT5616_PWR_*`, `RT5616_I2S1_SDP`, `RT5616_PLL_CTRL*`, `RT5616_JD_CTRL*`, `RT5616_GPIO_CTRL*`, EQ/DRC/HPF/3D controls). Common mask conventions are `*_MASK` plus `*_SFT`; many mux values are pre-shifted constants.
- Configuration surface: covers analog routing, mixer gates, gains, power domains, I2S/TDM framing, PLL source/dividers, depop/charge-pump, jack detect, GPIO muxing, EQ/DRC/MP3+/3D effects, HP calibration, and wind-noise detection. `RT5616_PLL_INP_MIN/MAX` and PLL field limits are the main numeric constraints.
- Dependencies/integration: intended to be consumed by an `rt5616.c`-style codec driver and regmap/ASoC control code. The private-register model uses `RT5616_PRIV_INDEX`/`RT5616_PRIV_DATA`, so driver code must treat those as an indexed secondary register bank.
- Risks: this header encodes many active-low mixer “mute” bits and pre-shifted values; misuse of `MASK` vs value macros is easy. Some names imply registers not shown in the top address list (for example comments for 0x2b/0x2c etc.), so call sites must align with datasheet/register access paths carefully.
- Study notes: good anchor groups are power (`RT5616_PWR_*`), serial format (`RT5616_I2S_*`, `RT5616_TDM_*`), clocking (`RT5616_GLB_CLK`, PLL macros), depop (`RT5616_DEPOP_*`, `RT5616_CHARGE_PUMP`), and jack/GPIO (`RT5616_JD_*`, `RT5616_GPIO_*`). The enums at the end are the only typed interface here.

## `sources/bpf-next/sound/soc/codecs/rt5631.c`
- Purpose: full ASoC codec driver for RT5631 over I2C/regmap. It registers controls, DAPM widgets/routes, DAI ops, power/bias handling, depop sequences, and clock/PLL programming.
- Core state: `struct rt5631_priv` stores `regmap`, `codec_version`, master/slave mode, `sysclk`, current RX/BCLK rates, and a software `dmic_used_flag`. That flag affects both mixer exposure and probe-time GPIO/DMIC programming.
- Important implementation pieces:
  - Regmap metadata: `rt5631_reg`, `rt5631_readable_register()`, `rt5631_volatile_register()`, `rt5631_regmap_config`.
  - Indexed private-register helpers: `rt5631_write_index()` / `rt5631_read_index()`.
  - Audio controls and topology: `rt5631_snd_controls`, large DAPM widget/route tables, and helper predicates like `check_sysclk1_source()` and `check_dacl_to_outmixl()`.
  - Headphone pop suppression: `onebit_depop_*()` and `depop_seq_*()` choose different magic register sequences depending on `codec_version`, invoked from `hp_event()`.
  - Clocking: PLL lookup tables (`codec_master_pll_div`, `codec_slave_pll_div`), sample-rate/BCLK tables (`coeff_div`), `get_coeff()`, and DAI ops (`rt5631_hifi_pcm_params`, `rt5631_hifi_codec_set_dai_fmt`, `rt5631_hifi_codec_set_dai_sysclk`, `rt5631_codec_set_dai_pll`).
- Dependencies/integration: built on Linux ASoC core, DAPM, regmap, and I2C component registration. It depends heavily on `rt5631.h` bit definitions; most routing/power semantics are encoded in header constants rather than local logic.
- Risks:
  - Many flows depend on hard-coded timing and undocumented “index” writes; regressions are likely if sequencing changes.
  - `dmic_used_flag` is software-controlled via mixer control and also read during probe, so runtime changes may not fully reconfigure hardware routing.
  - Clock configuration is table-driven; unsupported `sysclk`/rate/BCLK combinations fail with `-EINVAL`.
  - Several route predicates interpret mixer bits as inverted enables (`return !(reg & MASK)`), which is easy to misread.
- Study notes: trace three paths separately: DAI clock setup, DAPM graph construction, and HP depop event handling. Probe initializes bias, class-D behavior, and optional DMIC GPIO mode before the device becomes operational.

## `sources/bpf-next/sound/soc/codecs/rt5631.h`
- Purpose: register definition header for the RT5631 driver. It supplies the register addresses, indexed private-register offsets, and bitfield constants used throughout `rt5631.c`.
- Important symbols: top-level register addresses from `RT5631_RESET` through `RT5631_VENDOR_ID2`; secondary-bank register indices like `RT5631_TEST_MODE_CTRL`, `RT5631_CP_INTL_REG2`, `RT5631_SPK_INTL_CTRL`; global volume/mute conventions (`RT5631_L_MUTE`, `RT5631_L_EN`, `RT5631_VOL_MASK`).
- Configuration coverage: input mode selection, mixer inclusion bits for record/output/speaker paths, boost levels, DMIC enable/latch/clock selection, mux selectors for speaker/mono/HP outputs, I2S mode/format/word length, power domains, PLL source/control, depop control, jack detect, ALC, pseudo-stereo/spatial effect, and EQ enable bits.
- Dependencies/integration: consumed directly by `rt5631.c` for regmap readability lists, ALSA control definitions, DAPM widget power bits, depop magic sequences, and PLL/I2S programming.
- Risks: several constants mix “bit position” and “full mask/value” styles (`*_BIT`, `*_SHIFT`, `*_MASK`), so callers must choose the right form. Some semantic names are confusing or typo-prone (`PRECNET`, `DIMC`, duplicated shift-style definitions), which increases maintenance risk.
- Study notes: the most important clusters for understanding the driver are `PWR_MANAG_ADD[1-4]`, `SDP_CTRL`/`STEREO_AD_DA_CLK_CTRL`, `ADC_REC_MIXER`/`OUTMIXER_*`/`SPK_MIXER_CTRL`, and `DEPOP_FUN_CTRL_[1-2]`.

## `sources/bpf-next/sound/soc/codecs/rt5640.c`
- Purpose: ASoC codec driver for RT5640/RT5639/RT5642. It handles register defaults/patching, DAI clocking, DAPM topology, DMIC and ASRC configuration, headphone/lineout depop, suspend/resume, and fairly elaborate jack/button detection.
- Important implementation pieces:
  - Regmap setup: ranged private-register windowing via `rt5640_ranges`, startup patch `init_list`, large `rt5640_reg` defaults, and readable/volatile filters.
  - Controls/topology: generic controls plus RT5640-specific mono controls; large DAPM widget/route graphs with model-specific additions for RT5640/5642 vs RT5639.
  - Clocking: `get_sdp_info()` maps logical AIFs onto physical IF1/IF2 wiring; `rt5640_hw_params()`, `rt5640_set_dai_fmt()`, `rt5640_set_dai_sysclk()`, and `rt5640_set_dai_pll()` use `rl6231` helpers for prediv and PLL code generation.
  - DMIC/ASRC helpers: `set_dmic_clk()`, exported `rt5640_dmic_enable()`, and exported `rt5640_sel_asrc_clk_src()` expose platform-controlled digital mic and async sample-rate conversion behavior.
  - Output power sequencing: `hp_amp_power_on()`, `rt5640_pmu_depop()`, `rt5640_hp_event()`, `rt5640_lout_event()`, `rt5640_hp_post_event()` implement pop suppression with private-register writes and fixed delays.
  - Jack detect/button press: exported OVCD helpers plus `rt5640_detect_headset()`, `rt5640_jack_work()`, `rt5640_button_press_work()`, IRQ handlers, and enable/disable helpers support both normal JD sources and a separate HDA-header mode.
- Dependencies/integration: depends on `rt5640.h` for register ABI and `rl6231.h` for common clock/PLL/DMIC math. Integrates with I2C, regmap, clk, GPIO descriptor, ACPI/OF property parsing, ALSA jack reporting, delayed work, and DAPM/component APIs.
- Risks:
  - Multiple hardware variants share one file; variant gating is based on reset ID and branch-specific widget/route tables, so wrong ID handling would miswire topology.
  - Jack/button detection relies on IRQ polarity, sticky OVCD behavior, and timed polling; race handling is present but still timing-sensitive.
  - Suspend/resume and jack-detect re-enable paths are stateful and conditional on `jd_src`, inversion, GPIO IRQ presence, and optional LDO/MCLK resources.
  - Several behaviors are magic-value-driven (`init_list`, depop private registers, `GCTL1` writes), making refactors high risk without datasheet confirmation.
- Study notes: the file is easiest to understand in layers: regmap/variant probe, DAI clock path, DAPM graph, then jack/OVCD state machine. Exported symbols (`rt5640_dmic_enable`, `rt5640_sel_asrc_clk_src`, OVCD helpers, `rt5640_detect_headset`) are the main external integration points for machine drivers/platform code.
