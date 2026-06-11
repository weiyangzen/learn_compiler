## `sources/bpf-next/sound/soc/codecs/da9055.c`
- ASoC I2C codec driver for Dialog DA9055, with a large inline register map, TLV/enum mixer controls, DAPM widgets/routes, DAI ops, reg defaults, and I2C component registration.
- Important symbols: `da9055_pll_div[]` encodes supported MCLK/FsDM combinations; `da9055_hw_params()` programs word length, sample-rate register, and PLL enable policy; `da9055_set_dai_fmt()` selects master/slave and bus format; `da9055_put_alc_sw()` performs ADC-based DC-offset calibration before enabling ALC.
- Dependencies/integration: uses `regmap`, `snd_soc_component_*`, DAPM, and optional `da9055_platform_data` for mic-bias source/voltage; OF match is `dlg,da9055-codec`; DAI name is `da9055-hifi`.
- Risks/study notes: non-PLL mode hardwires the SR register to 48 kHz and relies on fixed 12.288 MHz assumptions; supported clocking is table-driven and narrow; ALC enable mutates live MIC/ADC state and restores it manually; probe contains several magic initialization choices, especially PLL input range and mixer non-power bits.

## `sources/bpf-next/sound/soc/codecs/dmic.c`
- Generic platform “digital mic codec” that exposes only a capture DAI plus minimal DAPM power sequencing around an optional enable GPIO and optional `vref` regulator.
- Important symbols: `struct dmic` stores `gpio_en`, `vref`, and delay settings; `dmic_aif_event()` powers the mic on `POST_PMU` and off on `POST_PMD`; `dmic_daiops_trigger()` inserts a stop-time mode-switch delay.
- Dependencies/integration: platform driver `dmic-codec`, OF match `dmic-codec`, optional DT properties `num-channels`, `wakeup-delay-ms`, `modeswitch-delay-ms`, plus module params `wakeup_delay`/`modeswitch_delay` that override firmware values.
- Risks/study notes: capture rates are declared continuous and formats include DSD variants, so real capability checking is delegated elsewhere; shutdown delay uses `mdelay()` in trigger context; `modeswitch_delay` is clamped to `MAX_MODESWITCH_DELAY` but wakeup delay is not.

## `sources/bpf-next/sound/soc/codecs/es7134.c`
- Registerless platform ASoC driver for Everest DAC parts (`es7134`/`es7144`/`es7154`) that mainly validates clocking and instantiates a simple playback-only DAPM graph.
- Important symbols: `struct es7134_chip` parameterizes the DAI driver, valid clock modes, and optional extra widgets/routes; `es7134_check_mclk()` enforces allowed `mclk / rate` ratios; `es7134_set_fmt()` only accepts I2S, normal polarity, codec-as-consumer.
- Dependencies/integration: OF match data picks between `es7134_chip` and `es7154_chip`; extra routes model supply differences such as `PVDD` on ES7154; registration is via `devm_snd_soc_register_component()`.
- Risks/study notes: there is no bus programming path, so behavior depends entirely on external strapping/clocking; if no sysclk is provided, `hw_params()` accepts any listed rate; rate windows are hard-coded and leave gaps between mode ranges.

## `sources/bpf-next/sound/soc/codecs/es7241.c`
- GPIO-controlled platform ADC driver for ES7241 that selects hardware operating mode by toggling reset/M0/M1 pins instead of programming registers.
- Important symbols: `es7241_set_mode()` asserts reset, drives `m0`/`m1`, then releases reset; `es7241_hw_params()` chooses a clock mode by sample-rate band and either consumer or provider clocking; `es7241_set_fmt()` validates polarity, fixed bus format, and provider/consumer role.
- Dependencies/integration: OF match `everest,es7241`; DT property `everest,sdout-pull-down` switches the accepted audio format between I2S and left-justified; optional GPIOs `reset`, `m0`, `m1` are acquired in probe.
- Risks/study notes: mode selection calls `gpiod_set_value_cansleep()` on GPIOs obtained with `_optional()`, so this code path assumes those controls are actually present; consumer-mode validation uses explicit allowed `mclk/rate` ratios, provider mode allows only one fixed ratio per band.

## `sources/bpf-next/sound/soc/codecs/es8311.c`
- Full ES8311 I2C codec driver with regmap, clock-constraint logic, mixed playback/capture DAPM graph, kcontrols for ADC/DAC processing blocks, suspend/resume, and dynamic master/slave clock programming.
- Important symbols: `es8311_mclk_coeffs[]` plus `es8311_cmp_adj_mclk_coeff()` and `es8311_get_mclk_coeff()` implement the clock search; `es8311_hw_params()` programs word length, MCLK/BCLK source choice, pre-div/mult, ADC/DAC dividers, and in provider mode LRCLK/BCLK divisors; `es8311_set_dai_fmt()` handles provider role, format, DSP variants, and inversion.
- Dependencies/integration: I2C/OF (`everest,es8311`), optional `mclk` clock, regcache maple, DAI name `es8311`, stream names `AIF1 Playback` and `AIF1 Capture`, plus the local register header `es8311.h`.
- Risks/study notes: provider mode requires a configured MCLK; without MCLK, consumer mode falls back to using BCLK-derived internal MCLK and enforces divisibility constraints; many clock checks happen at `hw_params()` time, so invalid tuples fail late; reset/bias handling relies on undocumented-but-shared delays from ES8316.

## `sources/bpf-next/sound/soc/codecs/es8311.h`
- Register/bitfield header for ES8311, defining the codec ABI used by `es8311.c`.
- Important symbols: reset and clock manager fields (`ES8311_RESET_*`, `ES8311_CLKMGR*`), serial-port format/word-length fields (`ES8311_SDP_*`), power-domain fields in `SYS3/SYS4/SYS8`, ADC/DAC control field shifts and maxima, and chip-ID addresses.
- Dependencies/integration: consumed directly by the driver for `regmap_update_bits()`, kcontrol range limits, DAPM supplies, and clock-divider programming.
- Risks/study notes: the header encodes register semantics but no defaults or reset values; `ES8311_REG_MAX` defines the regmap upper bound, so extending the driver requires keeping this file and regmap config aligned.

## `sources/bpf-next/sound/soc/codecs/es8316.c`
- ES8316 I2C codec driver with playback/capture DAI, DAPM graph, sysclk-derived rate constraints, extensive analog routing, and integrated headset/button detect using a threaded IRQ plus mic-bias-assisted jack typing.
- Important symbols: `supported_mclk_lrck_ratios[]` and `es8316_set_dai_sysclk()` compute allowed rates; `es8316_pcm_hw_params()` optionally halves sysclk and programs LRCK/BCLK dividers and word length; `es8316_irq()` plus `es8316_enable_jack_detect()`/`es8316_disable_jack_detect()` manage headset state and button events.
- Dependencies/integration: optional `mclk`, regmap maple, OF `everest,es8316`, ACPI `ESSX8316`/`ESSX8336`, optional IRQ, and `everest,jack-detect-inverted` property; uses `snd_soc_jack` integration via `.set_jack`.
- Risks/study notes: several register writes are explicitly justified as vendor magic or unclear documentation; DAPM route comments note ADC capture can be silent unless DAC clock is also running; clock support is constrained to specific autodetected MCLK/LRCK ratios and may reject otherwise plausible tuples.

## `sources/bpf-next/sound/soc/codecs/es8316.h`
- Register map and bitfield definitions for ES8316, covering reset, clock manager, serial-port control, analog power, ADC/DAC blocks, GPIO/jack-detect state, and test mode.
- Important symbols: `ES8316_SERDATA*` format/length fields, `ES8316_CLKMGR_CLKSW_*` clock enables and divide-by-2 bit, headphone detect flags, and interrupt-enable bits in `GPIO_DEBOUNCE`.
- Dependencies/integration: this header is the ABI contract for the ES8316 driver’s `regmap_update_bits()` usage, DAPM power widgets, jack detect, and PCM parameter programming.
- Risks/study notes: some field names are offset-based rather than mask-based, matching older code style; the header exposes only what this driver needs, not a complete documented register model.

## `sources/bpf-next/sound/soc/codecs/es8323.c`
- Modernized ES8323 I2C codec driver with reg defaults, playback/capture controls, DAPM routing for ADC/DAC plus bypass mixers, sysclk-based rate constraints, and suspend/resume/bias handling.
- Important symbols: `es8323_reg_defaults[]` seeds regcache; `es8323_coeff_div[]` maps MCLK/rate to `fs/sr/usb` fields; `es8323_set_dai_sysclk()` selects one of three hard-coded constraint lists; `es8323_pcm_hw_params()` applies MCLK÷2 fallback, FS fields, and word length.
- Dependencies/integration: optional `mclk`, regmap maple, I2C/OF/ACPI matches, DAI `ES8323 HiFi`, and shared register definitions from `es8323.h`.
- Risks/study notes: valid rates are constrained by hand-built lists rather than by searching `es8323_coeff_div[]`; the `rates_12` table visibly includes duplicates and a nonstandard `88235`, so constraint behavior deserves scrutiny; provider/slave terminology uses the newer `BC_*` clock-provider constants.

## `sources/bpf-next/sound/soc/codecs/es8323.h`
- ES8323 register/bitfield header that defines control, power, ADC/DAC, mixer, and sample-rate field encodings used by `es8323.c`.
- Important symbols: chip/ADC/DAC power bits, `MASTERMODE` flags for master mode/BCLK inversion/MCLK÷2, ADC/DAC format and word-length masks, ALC/noise-gate field offsets, and output volume register addresses.
- Dependencies/integration: all FS, format, mute, DAPM, and power sequencing in the driver is expressed in terms of these macros.
- Risks/study notes: the header mixes bit positions, masks, and register addresses in one namespace; when reviewing driver writes, check whether a macro is a shift/offset or a ready-to-use mask.

## `sources/bpf-next/sound/soc/codecs/es8326.c`
- Large ES8326 I2C codec driver covering playback/capture, custom kcontrols, DAPM, per-chip-version clock tables, headphone calibration, suspend/resume reinit, and elaborate headset/button detection with delayed work.
- Important symbols: `coeff_div_v0[]` and `coeff_div_v3[]` hold version-specific clock register tuples; `es8326_pcm_hw_params()` selects one table by chip version and writes eight clock registers; `es8326_mute()` folds calibration, DAC mute, HP driver sequencing, and ADC mute/micbias handling into stream mute; `es8326_jack_detect_handler()` and `es8326_jack_button_handler()` implement jack type and button logic.
- Dependencies/integration: optional `mclk`, I2C IRQ, regmap rbtree, OF/ACPI properties `everest,jack-detect-inverted`, `everest,jack-pol`, `everest,interrupt-src`, `everest,interrupt-clk`, and `snd_soc_jack` hookup via `.set_jack`.
- Risks/study notes: `es8326_pcm_hw_params()` only warns when no clock coefficient matches and still returns success, leaving previous clock programming in place; `es8326_jack_button_handler()` uses `static` function locals, so button state is shared across all codec instances; many register sequences are magic and highly timing-dependent.

## `sources/bpf-next/sound/soc/codecs/es8326.h`
- ES8326 register/bitfield header for the complex codec/jack-detect implementation.
- Important symbols: clocking registers `CLK_DIV*`/`CLK_*`, format encodings in `ES8326_FMT`, ADC source selectors, headphone detect mode/status bits, interrupt-source bits, SDIN/SDOUT pin mux constants, and chip-version identifiers.
- Dependencies/integration: used heavily by `es8326.c` for regmap programming, custom controls, coefficient tables, IRQ/jack logic, and power/calibration flows.
- Risks/study notes: this header exposes a wide, sparse address map up to `0xFF`; several macros represent literal field values rather than masks, so correctness depends on pairing them with the right `update_bits()` mask.

## `sources/bpf-next/sound/soc/codecs/es8328-i2c.c`
- Thin I2C transport wrapper for the shared ES8328 core.
- Important symbols: `es8328_i2c_probe()` initializes an I2C regmap and forwards to common `es8328_probe()`; ID tables include both `es8328` and `es8388`.
- Dependencies/integration: depends entirely on `es8328_regmap_config` and `es8328_probe()` exported from `es8328.c`; OF matches both `everest,es8328` and `everest,es8388`.
- Risks/study notes: all functional behavior lives in the shared core; transport-specific review is mainly about binding names and regmap instantiation.

## `sources/bpf-next/sound/soc/codecs/es8328-spi.c`
- Thin SPI transport wrapper for the shared ES8328 core.
- Important symbols: `es8328_spi_probe()` creates a SPI regmap and calls common `es8328_probe()`.
- Dependencies/integration: shares the same common core and regmap config as the I2C driver, but OF matching only advertises `everest,es8328`.
- Risks/study notes: no SPI-specific policy beyond regmap setup; unlike the I2C wrapper, this file does not declare an `es8388` compatible.

## `sources/bpf-next/sound/soc/codecs/es8328.c`
- Shared ES8328 codec core implementing clocks, regulators, regmap-backed ASoC component registration, playback/capture controls, DAPM routing, deemphasis handling, and DAI ops used by both I2C and SPI frontends.
- Important symbols: `constraints_12288`/`constraints_11289` plus `ratios_*` drive provider-mode rate selection; `es8328_set_sysclk()` maps rounded MCLK values to constraint tables and optional MCLK÷2 mode; `es8328_hw_params()` programs word length, sample-rate ratio, and deemphasis state; `es8328_set_dai_fmt()` handles provider role and I2S/left/right-justified formats.
- Dependencies/integration: requires four regulators (`DVDD`, `AVDD`, `PVDD`, `HPVDD`), a clock, and a transport-provided regmap; exports `es8328_regmap_config` and `es8328_probe()` for `es8328-i2c.c` and `es8328-spi.c`.
- Risks/study notes: provider-mode rate support is limited to two MCLK families with a coarse 100 Hz rounding rule; slave mode skips rate constraints entirely; the comment naming “sgtl5000” supplies is a visible copy/paste artifact and not functional.

## `sources/bpf-next/sound/soc/codecs/es8328.h`
- Public header for the ES8328 core, exporting probe/regmap interfaces plus the codec register map and field encodings.
- Important symbols: `es8328_probe()`, `es8328_regmap_config`, power and serial-port register definitions, DAC/ADC format and rate masks, mixer routing bits, deemphasis settings, and output-volume maxima.
- Dependencies/integration: consumed by the shared core and both transport wrappers; this file is the stable local interface for any future bus frontends.
- Risks/study notes: the header mixes exported function declarations with low-level register definitions; several macros are legacy-style literal values rather than `BIT()`/`GENMASK()` masks, so call-site review should verify shift usage carefully.
