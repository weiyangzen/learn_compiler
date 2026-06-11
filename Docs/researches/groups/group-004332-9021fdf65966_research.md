## `sources/bpf-next/sound/soc/codecs/wm2200.c`
Linux ASoC codec driver for the Wolfson `WM2200` audio chip on I2C. The file owns low-level register access, power/reset sequencing, DSP memory mapping, DAI clock/format configuration, DAPM topology, ALSA mixer controls, FLL programming, runtime PM, and IRQ handling.

Important symbols and configuration:
- `struct wm2200_priv`: per-device state, including two `wm_adsp` instances, `regmap`, platform data, regulator/GPIO handles, FLL state, revision, `sysclk`, and `symmetric_rates`.
- DSP memory mapping is modeled with `wm2200_ranges[]` plus `wm2200_dsp{1,2}_regions[]`; these extend regmap beyond `WM2200_MAX_REGISTER` so firmware/DSP memories can be addressed through paged windows.
- `wm2200_reg_defaults[]` is the register reset/cache baseline; `wm2200_volatile_register()` and `wm2200_readable_register()` explicitly define regmap behavior and must stay aligned with hardware-visible registers.
- `wm2200_reva_patch[]` is a silicon revision workaround applied to rev A/B (`rev` 0 or 1) before reset.
- ALSA controls are exposed through `wm2200_snd_controls[]`; the file heavily uses macros such as `WM2200_MIXER_ENUMS`, `WM2200_DSP_ENUMS`, `WM2200_MIXER_WIDGETS`, and route macros to generate a very large mixer/routing graph.
- `wm2200_dapm_widgets[]` and `wm2200_dapm_routes[]` define the power/audio graph, including inputs, EQ/LHPF blocks, two ADSPs, AIF RX/TX, earpiece drivers, speaker path, and AEC loopback.
- DAI behavior is centered in `wm2200_set_fmt()`, `wm2200_hw_params()`, `wm2200_set_sysclk()`, and `wm2200_set_fll()`. Supported sysclk rates are only `22.5792 MHz` and `24.576 MHz`; DAI formats are only `DSP_A` and `I2S`; rates exported to ALSA are `8 kHz` to `48 kHz` despite larger internal sample-rate tables.

Dependencies and integration role:
- Depends on Linux kernel subsystems: `regmap`, `i2c`, GPIO descriptors, regulators, runtime PM, IRQs, and ASoC core/DAPM/control APIs.
- Integrates with Wolfson/Cirrus DSP support via `wm_adsp.h`, `WM_ADSP_FW_CONTROL`, `WM_ADSP1(...)`, and `wm_adsp1_init()`. Firmware loading/control is delegated to that shared DSP layer, while this file supplies addresses and clocking metadata.
- Uses platform data from `struct wm2200_pdata` for GPIO defaults, micbias setup, input mode, and DMIC supply mode.

Risks and edge cases visible here:
- Error cleanup paths call `gpiod_set_value_cansleep(wm2200->reset, ...)` and `...ldo_ena...` without checking for `NULL`; if optional GPIOs are absent, those labels rely on gpiolib tolerating null descriptors.
- `wm2200_hw_params()` chooses BCLK divisors from two fixed tables based on whether `sysclk % 4000`; this is rigid and rejects many otherwise plausible clocking combinations.
- Exported PCM rates stop at `48 kHz`, but internal rate tables and register support cover much more. Any future change to supported ALSA rates must also revisit divider logic, symmetric-rate behavior, and DAPM/DSP assumptions.
- `wm2200_set_fmt()` writes LRCLK master/invert bits into both `AUDIO_IF_1_2` and `_1_3`; that looks intentional for TX/RX path symmetry but is easy to break when modifying interface programming.
- FLL locking behavior depends on IRQ availability: with IRQ it waits on `completion`, otherwise polls raw interrupt status. Timeout values are short (`2` iterations with IRQ, `50` without), so marginal hardware/clock setups may fail.
- Revision patch application occurs before `wm2200_reset()`, so understanding hardware reset semantics is important if changing probe sequencing.

Study notes:
- The fastest way to read this file is by subsystem: `regmap` model first, then DAI/FLL clocking, then DAPM/control macro expansion, then probe/power management.
- The mixer/DAPM macro families encode most of the routing structure; expanding one instance such as `OUT1L` or `DSP1` clarifies the pattern for the rest.
- `symmetric_rates` is inferred from `GPIO_CTRL_1` in `wm2200_dai_probe()`, then affects whether capture/playback share LRCLK programming in `wm2200_hw_params()`.
- Probe sequence is hardware-critical: allocate state, init regmap/DSP descriptors, enable regulators, optionally enable LDO GPIO, acquire reset GPIO, validate ID/revision, apply patch, reset, program defaults, set up IRQ/runtime PM, then register the component.
