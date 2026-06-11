## `sources/bpf-next/sound/soc/codecs/sma1307.c`
- Purpose: full ASoC I2C codec/amp driver for SMA1307/SMA1307AQ; owns reg defaults, regmap access policy, ALSA controls, DAPM graph, DAI ops, fault polling, optional binary settings load, and AQ-specific post-init.
- Important symbols/config: `struct sma1307_priv`; PLL table `sma1307_pll_matches`; register defaults `sma1307_reg_def`; DAPM event handlers (`sma1307_aif_in_event`, `sma1307_sdo_event`, `sma1307_power_event`); DAI ops for format/sysclk/TDM/mute; firmware path `sma1307_setting.bin`; DT compatibles `irondevice,sma1307a` / `irondevice,sma1307aq`.
- Dependencies/integration/risks/study notes: depends on regmap, I2C, firmware loader, workqueues, and ASoC core; integrates as one DAI `"sma1307-amplifier"` plus many mixer controls. Visible risk points: `sma1307_binary_mode_put()` casts `snd_kcontrol_chip()` directly to `struct sma1307_priv *` instead of component->drvdata; `sma1307_setup_pll()` warns MCLK unsupported but still writes PLL registers using entry 0; `sma1307_set_binary()` validates writability against loop index rather than encoded register address; fault worker overwrites `envp[0]` on multiple faults and only frees the last allocation; binary file parsing assumes native-endian `int` packing from firmware bytes.

## `sources/bpf-next/sound/soc/codecs/sma1307.h`
- Purpose: shared ABI/header for the SMA1307 driver; defines enums, register addresses, bitfields, control names, and firmware layout metadata.
- Important symbols/config: `enum sma1307_fault/mode/sdo_mode/sdo_source`; `struct sma1307_setting_file`; clock IDs (`SMA1307_PLL_CLKIN_*`), firmware sizes (`SMA1307_SETTING_HEADER_SIZE`, `...DEFAULT_SIZE`), control/DAPM names, and the full register map through `SMA1307_FF_DEVICE_INDEX`.
- Dependencies/integration/risks/study notes: consumed heavily by `sma1307.c`; this file is the contract for regmap bit operations and user-visible control strings. Study the bitfield groups around interface format, PLL, TDM slot positions, and status bits first, since nearly every runtime path in the C file maps directly to these macros.

## `sources/bpf-next/sound/soc/codecs/spdif_receiver.c`
- Purpose: minimal stub ASoC component for SPDIF receive-only controllers that do not need a real codec; exposes one capture path from `"spdif-in"` to `"Capture"`.
- Important symbols/config: one DAPM input widget and route; `dir_stub_dai` named `"dir-hifi"` with very broad capture capabilities (`1..384` channels, `8000..768000` plus `128000`, IEC958 subframe support).
- Dependencies/integration/risks/study notes: platform driver matched by `"linux,spdif-dir"`; integrates by giving machine drivers a codec endpoint. Risk is intentionally low feature depth: no controls, no clocks, no validation beyond static capability advertisement, so board drivers must enforce any hardware-specific limits elsewhere.

## `sources/bpf-next/sound/soc/codecs/spdif_transmitter.c`
- Purpose: transmit-side counterpart to `spdif_receiver.c`; dummy ASoC codec for controllers operating as SPDIF DIT.
- Important symbols/config: one DAPM output widget/route; `dit_stub_dai` named `"dit-hifi"` advertising playback only, up to 384 channels, wide sample-rate range, and common PCM formats.
- Dependencies/integration/risks/study notes: platform driver matched by `"linux,spdif-dit"` and module alias `platform:spdif-dit`; purely structural integration for machine drivers. As with the receiver stub, there is no runtime hardware programming, so any true transport constraints live outside this file.

## `sources/bpf-next/sound/soc/codecs/src4xxx-i2c.c`
- Purpose: transport wrapper that binds TI SRC4392-class devices over I2C and hands a regmap to the shared SRC4XXX core.
- Important symbols/config: `src4xxx_i2c_probe()` calls `src4xxx_probe()` with `devm_regmap_init_i2c()` and `src4xxx_regmap_config`; ID/OF matches are `"src4392"` / `"ti,src4392"`.
- Dependencies/integration/risks/study notes: all policy lives in `src4xxx.c`/`.h`; this file only wires bus discovery to the common codec logic. Review it together with the core to understand probe sequencing.

## `sources/bpf-next/sound/soc/codecs/src4xxx.c`
- Purpose: common ASoC codec implementation for SRC4XXX; models two audio ports, DIT, DIR, SRC routing, volume, clock/master configuration, and hardware-param programming.
- Important symbols/config: `struct src4xxx`; DAPM muxes for Port A/B, DIT source, SRC source, and digital input; `src4xxx_set_dai_fmt()`, `src4xxx_set_mclk_hz()`, `src4xxx_hw_params()`; exported `src4xxx_probe()` and `src4xxx_regmap_config`.
- Dependencies/integration/risks/study notes: integrates through bus wrappers and registers two DAIs (`src4xxx-portA/B`). Visible concerns: DAPM routes reference `"SRC mclk source"` but no such widget/control appears in this file; `switch_mode` callback parameter to `src4xxx_probe()` is unused; right-justified format handling is hard-coded to `SRC4XXX_BUS_RIGHT_J_24` while advertised formats are only S16/S32; PLL programming only knows two `mclk_hz` values and otherwise logs a warning while continuing with dummy values.

## `sources/bpf-next/sound/soc/codecs/src4xxx.h`
- Purpose: register/bitfield header and exported core interface for SRC4XXX.
- Important symbols/config: power/reset bits, per-port bus-format macros, TX divider fields, receiver PLL/control registers, read-only status register constants, and prototypes for `src4xxx_probe()` plus `src4xxx_regmap_config`.
- Dependencies/integration/risks/study notes: this header is the register ABI used by both the I2C wrapper and the core. The `SRC4XXX_BUS_FMT(id)` / `SRC4XXX_BUS_CLK(id)` macros are especially central because the core uses DAI IDs as direct register selectors.

## `sources/bpf-next/sound/soc/codecs/ssm2305.c`
- Purpose: tiny GPIO-powered amplifier component; DAPM supply toggles a shutdown GPIO and connects stereo inputs directly to stereo outputs.
- Important symbols/config: `struct ssm2305` with `gpiod_shutdown`; `ssm2305_power_event()`; widgets `"L_IN"`, `"R_IN"`, `"L_OUT"`, `"R_OUT"`, and `"Power"`.
- Dependencies/integration/risks/study notes: platform driver matched by `"adi,ssm2305"`; no DAI, no regmap, no controls. Integration responsibility is mostly board description correctness for the `"shutdown"` GPIO; otherwise this is a pure power gate in the DAPM graph.

## `sources/bpf-next/sound/soc/codecs/ssm2518.c`
- Purpose: full-featured SSM2518 I2C amplifier/codec driver with playback controls, DRC controls, bias/power sequencing, sysclk constraint selection, TDM slot mapping, and interface-format programming.
- Important symbols/config: `struct ssm2518`; large register/bitfield definitions local to the file; rate/sysclk lookup tables and `ssm2518_lookup_mcs()`; DAI ops `hw_params`, `mute`, `set_fmt`, `set_tdm_slot`, `startup`; power sequencing via `ssm2518_set_power()` and bias callback.
- Dependencies/integration/risks/study notes: depends on regmap cache, optional enable GPIO, and ASoC core; exposes one playback DAI `"ssm2518-hifi"`. Visible risk points: several supported formats/rates are filtered indirectly by `sysclk` tables and `startup` constraints rather than by DAI caps alone; right-justified mode only accepts 16/24-bit samples in `hw_params`; the `ssm2518_sysclks_3072000` table includes `38864000`, which looks anomalous next to the surrounding frequency family and is worth checking against datasheet intent.

## `sources/bpf-next/sound/soc/codecs/ssm2518.h`
- Purpose: tiny public header exposing the sysclk selector ABI for the SSM2518 driver.
- Important symbols/config: `SSM2518_SYSCLK` and `enum ssm2518_sysclk_src` (`MCLK` vs `BCLK`).
- Dependencies/integration/risks/study notes: machine drivers need this header to call `.set_sysclk()` with the expected IDs. Everything else is intentionally private to `ssm2518.c`.

## `sources/bpf-next/sound/soc/codecs/ssm2602-i2c.c`
- Purpose: I2C transport glue for SSM2602/2603/2604, including per-device type selection via match data.
- Important symbols/config: `ssm2602_i2c_probe()` forwards device type plus `devm_regmap_init_i2c()` into `ssm2602_probe()`; I2C IDs encode `SSM2602` vs `SSM2604`.
- Dependencies/integration/risks/study notes: this wrapper is only bus plumbing; codec behavior is in `ssm2602.c`. The note about address selection from GPIO5 explains why the same driver services multiple 2-wire-address variants.

## `sources/bpf-next/sound/soc/codecs/ssm2602-spi.c`
- Purpose: SPI transport glue for SSM2602.
- Important symbols/config: `ssm2602_spi_probe()` always passes type `SSM2602` and a SPI regmap into `ssm2602_probe()`; OF match is `"adi,ssm2602"`.
- Dependencies/integration/risks/study notes: simplest possible wrapper; unlike the I2C path there is no type multiplexing and no special logic beyond bus selection.

## `sources/bpf-next/sound/soc/codecs/ssm2602.c`
- Purpose: main SSM2602/2604 codec implementation; handles regmap-backed cache, controls, DAPM topologies by chip type, sysclk/rate constraints, sample-rate coefficient selection, mute, bias sequencing, and format setup.
- Important symbols/config: `struct ssm2602_priv`; `ssm2602_coeff_table` and `ssm2602_get_coeff()`; patch sequence `ssm2602_patch`; separate base controls/routes for common `ssm260x` and type-specific `ssm2602`/`ssm2604`; exported `ssm2602_probe()` and `ssm2602_regmap_config`.
- Dependencies/integration/risks/study notes: bus wrappers supply regmap and type; one symmetric playback/capture DAI `"ssm2602-hifi"` is registered. Visible study points: register cache is essential because 2-wire mode is effectively write-only; `ssm2602_mic_switch_event()` adds a fixed 500 ms delay to avoid ADC pop/artifacts; `set_dai_sysclk()` doubles as both input-clock selection and output clock power control, so machine drivers must call it with correct `dir`.

## `sources/bpf-next/sound/soc/codecs/ssm2602.h`
- Purpose: public register/bitfield header plus exported core interface for SSM2602/2604.
- Important symbols/config: `enum ssm2602_type`, `enum ssm2602_clk`, full register addresses, field masks for volume/path/power/interface/sampling/active control, and declarations for `ssm2602_probe()` plus `ssm2602_regmap_config`.
- Dependencies/integration/risks/study notes: this is both the bus-wrapper interface and the in-driver register ABI. The sampling-field macros (`SRATE_*`) and power-field macros (`PWR_*`) are the key map for understanding `ssm2602.c`.

## `sources/bpf-next/sound/soc/codecs/ssm3515.c`
- Purpose: mono I2C audio amp driver for SSM3515 with simple playback controls, TDM/I2S configuration, register-cached reset/probe, and fault reporting on stream teardown.
- Important symbols/config: local register map for power/gain/DAC/SAI/status; controls for DAC volume, EMI mode, ramping, HPF, polarity, analog gain; DAI ops `mute`, `hw_params`, `set_fmt`, `set_tdm_slot`, `hw_free`; `ssm3515_read_faults()` decodes status bits into logs.
- Dependencies/integration/risks/study notes: integrates as one mono playback DAI `"SSM3515 SAI"` over I2C/regmap. Visible risk: `set_fmt()` always enables what the code calls “TDM mode” even for I2S/LJ and relies on empirical interpretation of `FSYNC_MODE`, so behavior is intentionally datasheet-sensitive; there is no interrupt-driven fault handling, only end-of-stream inspection.

## `sources/bpf-next/sound/soc/codecs/ssm4567.c`
- Purpose: I2C amplifier driver for SSM4567 with mono playback plus mono “sense” capture paths, register-cached power sequencing, TDM/PCM/PDM format setup, and simple playback controls.
- Important symbols/config: `struct ssm4567`; reg readability/writeability/volatility filters; playback controls on DAC volume/LPM/HPF; DAPM widgets for DAC, boost, current/voltage/VBAT sense; DAI ops `hw_params`, `mute`, `set_tdm_slot`, `set_fmt`; bias-based `ssm4567_set_power()`.
- Dependencies/integration/risks/study notes: exposes one duplex DAI `"ssm4567-hifi"` and relies on regmap cache during power-down. Study the SAI control split carefully: `set_fmt()` selects protocol/polarity, `set_tdm_slot()` selects BCLK count and slot, and `hw_params()` only sets the sample-rate band.

## `sources/bpf-next/sound/soc/codecs/sta32x.c`
- Purpose: large STA32x 2.1-channel digital amplifier driver with power-supply/clock/reset handling, DAI format/rate programming, many user controls, coefficient upload/readback, coefficient shadow RAM, and optional ESD watchdog recovery.
- Important symbols/config: `struct sta32x_priv`; regulator/clock/reset resources; coefficient helpers (`sta32x_coefficient_get/put`, `sta32x_sync_coef_shadow`, `sta32x_cache_sync`); watchdog path comparing cached vs uncached `CONFA`; DAI ops `set_sysclk`, `set_fmt`, `hw_params`; DT parser `sta32x_probe_dt()`.
- Dependencies/integration/risks/study notes: depends on external `sound/sta32x.h` platform data plus regulators, optional clock, optional reset GPIO, and regmap maple cache; integrates as one stereo playback DAI with 3 output widgets. Visible risk: `sta32x_probe()` dereferences `sta32x->pdata` extensively without a local null guard, so platform data / DT configuration appears mandatory in practice; coefficient/state recovery is complex and worth tracing alongside `sta32x.h` register definitions.

## `sources/bpf-next/sound/soc/codecs/sta32x.h`
- Purpose: private register and bitfield header for the STA32x driver, including coefficient-table index definitions.
- Important symbols/config: register addresses `STA32X_CONFA`..`STA32X_FDRC2`; control-field masks/shifts for audio interface, automode, limiter, coefficient update commands, and channel/output mapping; coefficient slot constants such as `STA32X_C1_BQ_BASE` and `STA32X_C3_MIX2`.
- Dependencies/integration/risks/study notes: this header is tightly coupled to the coefficient-control implementation in `sta32x.c`. The `CFUD` bits and coefficient index constants are the most important pieces for understanding the manual DSP upload path.

## `sources/bpf-next/sound/soc/codecs/sta350.c`
- Purpose: STA350 2.1-channel digital amplifier driver, structurally similar to STA32x but with STA350-specific register map, platform-data options, GPIO-controlled power-down/reset, and coefficient management.
- Important symbols/config: `struct sta350_priv`; regulator and GPIO resources; coefficient helpers mirroring STA32x; DAI ops `set_sysclk`, `set_fmt`, `hw_params`; DT parser `sta350_probe_dt()` including string-to-mode mapping for `"st,ffx-power-output-mode"`.
- Dependencies/integration/risks/study notes: integrates as one stereo playback DAI with three outputs and a large control surface; relies on platform data / DT for many hardware policies. Visible risk: `sta350_cache_sync()` reads `STA350_CFUD` into `mute` before writing `STA350_MMUTE`, which looks like a likely typo and could restore the wrong mute state after cache sync; as in STA32x, `pdata` is assumed present by probe logic.

## `sources/bpf-next/sound/soc/codecs/sta350.h`
- Purpose: private STA350 register/bitfield header, including DSP coefficient indices and miscellaneous-control fields.
- Important symbols/config: register map through `STA350_MISC2`; masks/shifts for `CONFA`..`CONFF`, mute bits, automode, channel config, coefficient update, and misc registers (`STA350_MISC1_*`, `STA350_MISC2_PNDLSL_*`).
- Dependencies/integration/risks/study notes: this file is the low-level contract for `sta350.c`; coefficient index constants and `MISC` field macros are the fastest way to decode the long platform-data programming sequence in probe.
