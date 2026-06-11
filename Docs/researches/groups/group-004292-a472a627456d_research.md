## `sources/bpf-next/sound/soc/codecs/max98090.c`
- Purpose: full ALSA SoC codec driver for MAX98090/MAX98091 over I2C, covering regmap defaults, mixer/volume controls, DAPM graph, DAI clocking, jack detect, IRQ handling, and PM.
- Important symbols: `max98090_reg`, `max98090_volatile_register()`, `max98090_readable_register()`, `max98090_reset()`, large `max98090_snd_controls[]` / `max98091_snd_controls[]`, DAPM widget/route tables, `max98090_configure_bclk()`, `max98090_configure_dmic()`, DAI ops (`set_sysclk`, `set_fmt`, `set_tdm_slot`, `hw_params`, `trigger`), jack/PLL work items, `max98090_probe()`, and the exported `max98090_mic_detect()`.
- Dependencies: Linux regmap/I2C/clk/PM/workqueue APIs, ASoC control and DAPM helpers, external ABI from `<sound/max98090.h>`, and local register/bit macros from `max98090.h`.
- Integration role: registers one `"HiFi"` DAI, dynamically adds extra controls/routes when revision identifies MAX98091, and exposes interrupt-driven headset reporting to machine drivers through `max98090_mic_detect()`.
- Risks: format advertisement and runtime handling are inconsistent; the DAI advertises `S24_LE`, but `max98090_dai_hw_params()` only accepts width 16. TDM is also narrowly constrained to 16-bit slots and matching TX/RX masks. Several controls cache “last selected” gain in software (`pa1en`, `pa2en`, `sidetone`), so correctness depends on synchronized power events and register reads.
- Study notes: the driver is heavily table-driven. The key behavior split is analog/DAPM routing versus digital clocking/PLL logic, with `max98091` mainly extending DMIC3/4-related controls and routes.

## `sources/bpf-next/sound/soc/codecs/max98090.h`
- Purpose: local hardware description header for MAX98090/MAX98091 register addresses, bitfields, device types, and driver-private state.
- Important symbols: register map constants `M98090_REG_*`, bitfield masks/shifts for clocks, ADC/DAC, mixers, DSP, jack detect, `MAX98090_DEFAULT_DMIC_FREQ`, revision IDs `M98090_REVA`/`M98091_REVA`, `enum max98090_type`, `struct max98090_cdata`, `struct max98090_priv`, and `max98090_mic_detect()` declaration.
- Dependencies: kernel types for `regmap`, `clk`, `snd_soc_component`, `snd_soc_jack`; external platform-data type comes from `<sound/max98090.h>`.
- Integration role: this is the ABI between `max98090.c` and the hardware definition. The private struct also documents the software state the C file preserves across DAPM and PM events.
- Risks: several `*_NUM` macros are semantic maxima rather than raw bit capacities, so they are not interchangeable with mask widths. `M98090_BSEL_MASK` is defined as a 1-bit mask while symbolic values `M98090_BSEL_48`/`_64` use multi-bit encodings, which is easy to misuse.
- Study notes: this header exposes that the driver keeps shadow state for mic preamp enable levels, sidetone level, TDM slots, jack state, and deferred shutdown handling.

## `sources/bpf-next/sound/soc/codecs/max98095.c`
- Purpose: ALSA SoC codec driver for MAX98095 with three DAIs, analog routing, jack detection, and platform-data-driven EQ/biquad programming.
- Important symbols: `max98095_reg_def`, regmap access policy helpers, `m98095_eq_band()` / `m98095_biquad_band()`, large control/DAPM tables, three DAI `hw_params`/`set_fmt` implementations, `max98095_handle_eq_pdata()`, `max98095_handle_bq_pdata()`, `max98095_jack_detect()`, `max98095_reset()`, and `max98095_probe()`.
- Dependencies: regmap/I2C/clk/mutex APIs, ASoC DAPM/control helpers, external ABI from `<sound/max98095.h>` for platform EQ/BQ config types, and local register macros from `max98095.h`.
- Integration role: registers `"HiFi"`, `"Aux"`, and `"Voice"` DAIs; optionally adds dynamic EQ/BQ enum controls from platform data; optionally installs threaded IRQ-based jack detection.
- Risks: the reset path does not restore explicit defaults; it writes back currently read register values across the cached range, which may not be a true reset. The lineout PGA event handler contains a `POST_PMU` branch, but the widgets only request `SND_SOC_DAPM_PRE_PMD`, so the enable-side branch appears unused. Format support is limited to I2S/left-justified despite multi-DAI complexity.
- Study notes: dynamic filter configuration is keyed by control name and nearest sample rate, so the pdata naming scheme is part of the effective control ABI.

## `sources/bpf-next/sound/soc/codecs/max98095.h`
- Purpose: register/bitfield definition header for MAX98095, including DSP coefficient window addresses and jack-detect control bits.
- Important symbols: `M98095_*` register addresses, DAI format/clock flags, mixer/power/jack bits, coefficient helpers `M98095_BYTE1/0`, EQ/BQ base addresses, `M98095_DEFAULT_SLEW_DELAY`, and `max98095_jack_detect()` declaration.
- Dependencies: consumed by `max98095.c`; external platform-data structures are not defined here but are expected from public sound headers.
- Integration role: central macro source for every register transaction in the C driver, including dynamic DSP coefficient uploads and jack-detect configuration.
- Risks: naming is uneven and can mislead review. Examples: both `M98095_013_JACK_INT_EN` and `M98095_014_JACK_INT_EN` exist, and `M98095_092_PWR_EN_OUT` overlaps naming with the 0x91 power register. This increases the chance of wrong-register edits.
- Study notes: the cached register range stops at `0x97`, while EQ/BQ coefficient windows use higher logical addresses; that split matters when reasoning about reset and regcache behavior.

## `sources/bpf-next/sound/soc/codecs/max98357a.c`
- Purpose: minimal platform codec/amp driver for MAX98357A/MAX98360A, using a GPIO `sdmode` pin instead of a register map.
- Important symbols: `struct max98357a_priv`, `max98357a_daiops_trigger()`, `max98357a_sdmode_event()`, tiny DAPM graph (`SD_MODE` -> `Speaker`), single playback DAI, and `max98357a_platform_probe()`.
- Dependencies: platform bus, GPIO descriptor API, ACPI/OF matching, ASoC DAPM and DAI helpers.
- Integration role: acts as a sink-only playback endpoint. Probe reads optional `sdmode` GPIO and optional `sdmode-delay` property, then registers a single `"HiFi"` playback DAI.
- Risks: start trigger uses `mdelay()`, so startup can busy-wait in the audio trigger path. There is no register-level hardware validation; correctness depends entirely on GPIO wiring and property values. Playback-only, no mixer state beyond `sdmode_switch`.
- Study notes: the DAPM event only toggles a software flag; the actual GPIO transition happens in the PCM trigger callback.

## `sources/bpf-next/sound/soc/codecs/max98363.c`
- Purpose: SoundWire ASoC driver for MAX98363, with runtime PM, regcache-backed resume, SoundWire stream attachment, and a small control set.
- Important symbols: `max98363_sdw_regmap`, `max98363_read_prop()`, `max98363_io_init()`, runtime `suspend`/`resume`, `max98363_sdw_dai_hw_params()`, `max98363_pcm_hw_free()`, `max98363_set_sdw_stream()`, `max98363_update_status()`, control tables, and `max98363_init()` / `max98363_sdw_probe()`.
- Dependencies: SoundWire slave APIs, runtime PM, regmap-over-SDW, ASoC DAI/component APIs, local macros from `max98363.h`.
- Integration role: registers one mono playback DAI (`max98363-aif1`) and binds/unbinds the SoundWire slave to a stream during PCM setup/teardown.
- Risks: `hw_params()` forces `stream_config.ch_count = 1`; multi-channel requests are effectively collapsed to mono. Resume depends on SoundWire attach completion and can timeout after 5 seconds when `unattach_request` is set. The driver is intentionally strict about playback-only direction.
- Study notes: initialization is split between codec registration and late SoundWire attach. The driver keeps the device runtime-suspended until enumeration completes to avoid ASoC/PM ordering problems.

## `sources/bpf-next/sound/soc/codecs/max98363.h`
- Purpose: compact local header for MAX98363 register addresses, a few field shifts, and the driver-private struct.
- Important symbols: `MAX98363_R2000_*` through `MAX98363_R21FF_REV_ID`, monitor/ramp shift macros, and `struct max98363_priv`.
- Dependencies: `regmap` and `sdw_slave` types from the kernel; used only by the companion C file.
- Integration role: defines the 32-bit register namespace that the SDW regmap uses and documents the minimal runtime state (`regmap`, `slave`, `hw_init`, `first_hw_init`).
- Risks: coverage is intentionally sparse; only the fields needed by the current driver are modeled. The `INTR_FALG` spelling is inconsistent but internally matched by the C file.
- Study notes: compared with the other Maxim headers here, this one is much smaller because the implementation exposes only a narrow feature set.

## `sources/bpf-next/sound/soc/codecs/max98371.c`
- Purpose: I2C ASoC driver for MAX98371 stereo speaker amplifier, with simple PCM format/rate setup, gain controls, and a minimal playback path.
- Important symbols: reg defaults and regmap policy, TLV controls for speaker/digital/DHT gains, enums for mono mix and HPF cutoff, `max98371_dai_set_fmt()`, `max98371_dai_hw_params()`, DAPM widgets/routes, and `max98371_i2c_probe()`.
- Dependencies: regmap over I2C, ASoC DAI/DAPM/control helpers, local macros from `max98371.h`.
- Integration role: registers one playback DAI (`max98371-aif1`) and powers `SPK_OUT` through `DAC` plus a `Global Enable` supply.
- Risks: visible capability mismatches are notable. The DAI advertises big-endian formats in `MAX98371_FORMATS`, but `hw_params()` checks little-endian formats. It also advertises `SNDRV_PCM_RATE_8000_48000`, while the rate switch only accepts 32k/44.1k/48k/88.2k/96k. This suggests stale format/rate declarations versus runtime support.
- Study notes: the driver always enables both RX channels and then selects `MONOMIX_RX_0_1`, so stereo input is explicitly collapsed into the speaker path.

## `sources/bpf-next/sound/soc/codecs/max98371.h`
- Purpose: local hardware-definition header for MAX98371 register addresses, bitfields, format constants, and private data.
- Important symbols: register macros such as `MAX98371_DAI_CLK`, `MAX98371_SPK_SR`, `MAX98371_FMT`, gain/DHT/global-enable/version fields, and `struct max98371_priv`.
- Dependencies: consumed by `max98371.c`.
- Integration role: provides all masks and encoded values used for PCM format, BCLK ratio, sample rate, mono mixing, gain, and power control.
- Risks: naming/typing is inconsistent in places (`M98371_DAI_CHANNEL_I2S` typo, width values as raw literals), so reviewers need to read use sites carefully. The header itself does not resolve the format/rate mismatch visible in the C file.
- Study notes: this is a very small companion header; almost all behavioral logic sits in the C file.

## `sources/bpf-next/sound/soc/codecs/max98373-i2c.c`
- Purpose: I2C transport-side driver for MAX98373, handling regmap defaults, PCM/I2S/TDM setup, suspend/resume cache policy, revision probing, and component registration.
- Important symbols: `max98373_i2c_cache_reg`, `max98373_reg`, `max98373_dai_set_fmt()`, `max98373_get_bclk_sel()`, `max98373_set_clock()`, `max98373_dai_hw_params()`, `max98373_dai_tdm_slot()`, regmap policy helpers, sleep PM ops, and `max98373_i2c_probe()`.
- Dependencies: regmap-I2C, ASoC DAI/component APIs, device properties, and multiple unresolved local symbols from `max98373.h` / companion code not shown here: `struct max98373_priv`, `max98373_reset()`, `max98373_slot_config()`, and `soc_codec_dev_max98373`.
- Integration role: registers one full-duplex DAI (`max98373-aif1`), configures PCM frame format and slot routing, caches readback-only measurement/state registers across suspend, and bridges the bus-specific side into the shared codec core.
- Risks: this file is only part of the implementation, so some behavior cannot be validated from the prompt alone. TDM RX-slot programming uses only the first two set bits in `rx_mask`; extra slots are ignored. Interleave mode changes IV ADC sample-rate programming above 16 kHz. The visible `module_i2c_driver(max98373_i2c_driver)` lacks a trailing semicolon in the snippet, which would be a compile error if literal.
- Study notes: the cache list is significant because those readback/state registers are volatile and would otherwise be lost across system sleep.
