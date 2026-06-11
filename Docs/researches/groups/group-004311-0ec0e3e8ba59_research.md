## `sources/bpf-next/sound/soc/codecs/rt5665.c`

Implements the Linux ASoC codec driver for Realtek `RT5665/RT5666` over I2C. It owns device bring-up, regmap setup, ALSA mixer controls, the full DAPM power/routing graph, DAI clock/format programming, headset/button detection, and analog calibration.

Important symbols/configuration:
- `struct rt5665_priv`: driver state for `regmap`, GPIOs, jack work items, PLL/sysclk state, per-AIF LRCK/BCLK/master mode, platform data, SAR/jack state, and calibration completion.
- `rt5665_reg[]`, `rt5665_volatile_register()`, `rt5665_readable_register()`, `rt5665_regmap`: define the register cache ABI and which registers must bypass caching.
- TLV/mixer control tables such as `rt5665_snd_controls[]`: expose ALSA kcontrols for HP/mono/output/DAC/ADC/boost gains and clock selection.
- Very large `rt5665_dapm_widgets[]` and `rt5665_dapm_routes[]`: encode the codec’s internal signal graph, power domains, muxes, TDM slot mapping, and event hooks.
- DAI-side hooks: `rt5665_hw_params()`, `rt5665_set_dai_fmt()`, `rt5665_set_tdm_slot()`, `rt5665_set_bclk_ratio()`, `rt5665_set_component_sysclk()`, `rt5665_set_component_pll()`.
- Jack/calibration paths: `rt5665_headset_detect()`, `rt5665_button_detect()`, `rt5665_enable_push_button_irq()`, IRQ/work handlers, `rt5665_calibrate()`.

Dependencies/integration:
- Uses kernel subsystems `regmap`, `gpiod`, regulators, threaded IRQs, delayed work, PM, and ASoC core/DAPM APIs.
- Depends on `rl6231.h` helpers for PLL math and DMIC clock/pre-divider calculation.
- Consumes platform/DT data from `<sound/rt5665.h>` plus local register definitions in `rt5665.h`.
- Registers as an `i2c_driver`; `rt5665_i2c_probe()` validates `RT5665_DEVICE_ID`, applies DT/platform pin settings, requests supplies/GPIOs/IRQ, and registers one component with five DAIs.

Integration role:
- This is the functional center of the codec support: machine drivers bind DAIs/jacks/clocks to it, while this file translates ALSA/DAPM operations into register writes and board-specific jack/DMIC behavior.
- The DAPM graph is especially important for understanding how analog inputs, ADC mixers, digital interfaces, DAC mixers, headphone/mono/line outputs, PDM, ASRC, and TDM slots interconnect.

Risks:
- Several work handlers spin with repeated `usleep_range()` until `component`, card instantiation, or calibration readiness becomes true; there is no timeout in those waits.
- `rt5665_hw_params()` calls `rt5665_set_tdm_slot()` for channel counts `> 2` but ignores its return value; unsupported 3/5/7-channel cases would not fail cleanly here.
- Calibration is a hard-coded register script with polling/timeouts and cache bypass; it is hardware-sensitive and difficult to validate without datasheet context.
- In `rt5665_jack_detect_handler()`, the unexpected button-code path overwrites `btn_type` with `0` before logging, so diagnostics lose the real value.
- Large DAPM route tables are mechanically fragile; small mux/mask mistakes can silently break audio paths.

Study notes:
- Read in this order: `rt5665_priv` -> `i2c_probe` -> jack/calibration paths -> DAI clocking/format functions -> DAPM widgets/routes.
- Treat the DAPM tables as the codec topology/ABI; they explain far more of the hardware than the imperative code does.
- The visible file already covers most externally meaningful behavior: initialization, routing, kcontrols, clocking, TDM mapping, and jack detection.

## `sources/bpf-next/sound/soc/codecs/rt5665.h`

Local register-definition header for the codec driver. It names register addresses, bit masks/shifts, clock source enums, DAI IDs, codec IDs, and filter selectors used by `rt5665.c`.

Important symbols/configuration:
- Register map constants from `RT5665_RESET` through `RT5665_I2C_MODE`, matching the device’s 16-bit register space.
- Bitfield macros for nearly every functional block: gains/mutes, mixer selects, power gates, DMIC routing, I2S/TDM formatting, PLL/global clocking, GPIO muxing, jack detect, depop, silence detect, SAR/button detect, and calibration.
- Driver-local enums:
  - system clock source: `RT5665_SCLK_S_*`
  - PLL source: `RT5665_PLL1_S_*`
  - DAI IDs: `RT5665_AIF1_1` .. `RT5665_AIF3`
  - codec variants: `CODEC_5665`, `CODEC_5666`
  - ASRC/clock selector values like `RT5665_CLK_SEL_I2S1_ASRC`.
- `DEVICE_ID 0x6451`: used by probe-time identity checking.

Dependencies/integration:
- Includes `<sound/rt5665.h>`, so this header extends public/platform-facing codec definitions with driver-private register and bitfield detail.
- Serves as the low-level ABI contract consumed throughout `rt5665.c`; almost every `snd_soc_component_update_bits()` call references macros from here.

Integration role:
- This file is the hardware programming vocabulary for the driver. Without it, the `.c` file’s DAPM routes, control tables, clock setup, and probe-time pin/power programming would be opaque magic numbers.
- It also defines the indexing contract for per-interface arrays in `struct rt5665_priv` via `RT5665_AIFS` and DAI ID enums.

Risks:
- Manual register headers are typo-prone. Some comments already look inconsistent, for example duplicated/misaligned section comments and address annotations.
- Macro correctness is critical because the C file relies on these masks directly; a single wrong shift/value would misprogram hardware with no type safety.
- `RT5665_AM_EN` and `RT5665_AM_DIS` are both defined as `(0x1 << 7)`, which is suspicious in isolation and worth checking against the datasheet or upstream history.

Study notes:
- Use this as a lookup table while reading the C file, not as a standalone narrative.
- The most useful sections for first-pass understanding are: power (`PWR_*`), serial format/TDM (`I2S*`, `TDM_*`), GPIO muxing, ASRC/PLL/global clocking, and jack/SAR/button-detect definitions.
- The enum blocks at the end explain how the driver indexes interfaces and selects clock sources.
