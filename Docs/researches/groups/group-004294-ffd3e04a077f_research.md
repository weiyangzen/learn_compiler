## `sources/bpf-next/sound/soc/codecs/max98520.c`
- Purpose: ASoC I2C codec/amp driver for MAX98520. It exposes one playback DAI (`max98520-aif1`), mixer/volume/DHT/ADC controls, and DAPM power sequencing for the amplifier.
- Key symbols/config: `max98520_dai_set_fmt`, `max98520_dai_hw_params`, `max98520_dai_tdm_slot`, `max98520_set_clock`, `max98520_probe`, and `max98520_i2c_probe`. Regmap is 16-bit addressed/8-bit valued with explicit readable/volatile callbacks and `REGCACHE_RBTREE`.
- Dependencies/integration: Depends on ALSA SoC core, regmap, I2C, optional reset GPIO, and DT/OF match `"maxim,max98520"`. Probe resets the chip, preloads PCM routing/defaults, enables DC blocker/clock monitor, then registers the component/DAI.
- Risks/study notes: Two code/header interactions look suspicious. `MAX98520_PCM_FORMAT_*` constants are already shifted in the header, but `max98520_dai_set_fmt()` shifts `format` again before writing `MAX98520_R2040_PCM_MODE_CFG`. Also TDM RX slot programming relies on `MAX98520_PCM_DMIX_CH1_SHIFT`/`_MASK`, whose header definitions appear inconsistent with an 8-bit register.

## `sources/bpf-next/sound/soc/codecs/max98520.h`
- Purpose: Register map, bitfield definitions, sample-rate encodings, and `struct max98520_priv` shared by the MAX98520 driver.
- Important symbols: PCM mode/clock fields (`MAX98520_PCM_MODE_CFG_*`, `MAX98520_PCM_CLK_SETUP_BSEL_MASK`, `MAX98520_PCM_SR_*`), DHT/ADC bits, and private state (`regmap`, `reset_gpio`, `ch_size`, `tdm_mode`).
- Integration role: This header is the ABI between the driver logic and device register layout; nearly every regmap access in `max98520.c` is parameterized by these macros.
- Risks/study notes: `MAX98520_PCM_FORMAT_*` values are encoded as already-shifted field values, so callers must not shift them again. `MAX98520_PCM_DMIX_CH1_SHIFT` is defined as `(0xF << 0)` instead of a plain shift count, which makes `MAX98520_PCM_DMIX_CH1_SRC_MASK` and `rx_mask << MAX98520_PCM_DMIX_CH1_SHIFT` look wrong.

## `sources/bpf-next/sound/soc/codecs/max9860.c`
- Purpose: ASoC driver for the MAX9860 mono voice codec, supporting playback and capture with PLL/integer-clock setup and runtime PM around the DVDDIO regulator.
- Key symbols/config: `max9860_hw_params` computes interface bits, BCLK selection, `SYSCLK`, and PLL divisor `n`; `max9860_set_fmt` stores master/slave mode; `max9860_set_bias_level` toggles `MAX9860_SHDN`; suspend/resume manage `DVDDIO` and `PSCLK`.
- Dependencies/integration: Uses I2C/regmap, one regulator (`DVDDIO`), an MCLK clock input, runtime PM, and ALSA DAPM/kcontrols. Probe enables the regulator, computes prescaler state (`psclk`, `pclk_rate`), writes reset defaults, clears interrupt status, then registers the component.
- Risks/study notes: Clocking logic is the core of this file. Integer clock mode is only attempted for 8/16 kHz in master mode with a small set of exact `pclk` values; everything else falls back to PLL mode. The driver stores `fmt` and expects machine drivers to call `.set_fmt()` before `.hw_params()`.

## `sources/bpf-next/sound/soc/codecs/max9860.h`
- Purpose: Register addresses and bitfield constants for MAX9860.
- Important symbols: Interface bits (`MAX9860_MASTER`, `MAX9860_WCI`, `MAX9860_DBCI`, `MAX9860_TDM`), clock bits (`MAX9860_PSCLK*`, `MAX9860_FREQ*`, `MAX9860_PLL`), gain/filter/AGC fields, and power bits in `MAX9860_PWRMAN`.
- Integration role: Encodes the entire programming model consumed by `max9860.c`, especially its `IFC1A/IFC1B`, `SYSCLK`, AGC, and gain control paths.
- Risks/study notes: Several “MIN/MAX” names describe control encoding rather than semantic bounds, e.g. `MAX9860_ADCxL_MIN`, `MAX9860_PGAM_MIN`, `MAX9860_AGCTH_MIN`; reading control declarations together with these macros is necessary to understand inverted scales.

## `sources/bpf-next/sound/soc/codecs/max9867.c`
- Purpose: ASoC stereo codec driver for MAX9867 with playback/capture, DMIC selection, sidetone, filter control, and explicit master/slave clock programming.
- Key symbols/config: `max9867_set_dai_sysclk` chooses prescaler and rate constraints, `max9867_dai_set_fmt` programs provider mode/I2S vs DSP_A, `max9867_dai_hw_params` computes NI and BCLK settings, and `max9867_filter_set` blocks DSP filter mode changes while ADC/DAC paths are active.
- Dependencies/integration: Uses I2C/regmap, a managed MCLK, ALSA controls/DAPM, and optional OF match `"maxim,max9867"`. The DAI startup hook constrains rates based on whether `sysclk` aligns to the 44.1 kHz or 48 kHz families.
- Risks/study notes: Filter-mode switching intentionally forces codec shutdown before flipping `MAX9867_CODECFLTR_MODE`; this is a behavioral hotspot. Probe registers the component before fetching `mclk`, so bias-level code relies on registration order not triggering clock use too early.

## `sources/bpf-next/sound/soc/codecs/max9867.h`
- Purpose: Register and field definitions for MAX9867.
- Important symbols: `MAX9867_SYSCLK` prescaler/frequency fields, `MAX9867_AUDIOCLKHIGH/LOW` NI+PLL fields, `MAX9867_IFC1A/IFC1B` serial interface bits, filter/gain registers, and `MAX9867_PWRMAN_SHDN`.
- Integration role: Backs all serial-format, power, and analog gain programming done in `max9867.c`.
- Risks/study notes: `MAX9867_IFC1B_BCLK_MASK` is only the low 3 bits, so callers must preserve unrelated `IFC1B` bits explicitly. `MAX9867_CACHEREGNUM` appears legacy and is unused in the visible driver.

## `sources/bpf-next/sound/soc/codecs/max9877.c`
- Purpose: Minimal ASoC amp driver for MAX9877. It exposes gain/mode controls and a simple DAPM graph without any PCM DAI.
- Key symbols/config: Small `max9877_regs` reset table, TLV ranges for input/output gain, output/oscillator enums, and the `SHDN` DAPM PGA used as the power gate.
- Dependencies/integration: Uses I2C + regmap and registers only a component, no DAI. Probe explicitly writes the reset defaults to force a known power-on state.
- Risks/study notes: This is mostly a control-surface driver. There is no revision check, DT match table, or register access filtering, so integration assumes a simple fixed-function amplifier on I2C.

## `sources/bpf-next/sound/soc/codecs/max9877.h`
- Purpose: Very small register/bitfield header for MAX9877.
- Important symbols: Register indexes `MAX9877_INPUT_MODE`..`MAX9877_OUTPUT_MODE`, input stereo/ZCD bits, and output mode/oscillator/bypass/shutdown masks.
- Integration role: Supplies the enum/control field locations used directly by `max9877.c`.
- Risks/study notes: The header is intentionally tiny; there is no private-state struct because the driver keeps no per-device software state beyond regmap-managed registers.

## `sources/bpf-next/sound/soc/codecs/max98925.c`
- Purpose: ASoC smart-amp driver for MAX98925 with playback/capture DAI, speaker controls, boost/ALC tuning, and VMON/IMON sense-slot configuration.
- Key symbols/config: `max98925_set_sense_data`, `max98925_dai_set_fmt`, `max98925_set_clock`, `max98925_dai_hw_params`, and the `rate_table` mapping sample rates plus `(n,m)` divisors for supported MCLK families.
- Dependencies/integration: Uses I2C/regmap, DT properties `vmon-slot-no` and `imon-slot-no`, and ALSA DAPM. Probe validates revision (`MAX98925_VERSION`/`MAX98925_VERSION1`), initializes routing/filter/ALC defaults, and registers the component/DAI.
- Risks/study notes: The clock path is tightly constrained: `sysclk` support is limited to four hard-coded frequencies and BCLK/LRCLK ratios 32/48/64. Sense-slot configuration is only applied in consumer-clock mode inside `.set_fmt()`, so machine-driver behavior depends on whether the codec is provider or consumer.

## `sources/bpf-next/sound/soc/codecs/max98925.h`
- Purpose: Large register/bitfield map plus `struct max98925_priv` for MAX98925.
- Important symbols: DAI clock/format fields, DOUT sense-slot definitions, gain/ALC/boost registers, revision constants, and private software state (`sysclk`, `v_slot`, `i_slot`, `ch_size`, `component`).
- Integration role: Encodes the full smart-amp programming surface used by `max98925.c`, especially the VI telemetry path and clock-divider programming.
- Risks/study notes: `MAX98925_REG_CNT` references `MAX98925_R03A_BOOST_LIMITER`, which is not defined in the visible header; it is harmless here because unused, but it is a latent compile/integration hazard if referenced elsewhere.

## `sources/bpf-next/sound/soc/codecs/max98926.c`
- Purpose: ASoC driver for MAX98926, closely related to MAX98925 but with optional interleave mode and explicit PCM/PDM routing controls.
- Key symbols/config: `max98926_set_sense_data`, `max98926_dai_set_fmt`, `max98926_dai_hw_params`, DAPM mixers/muxes for PCM vs PDM, and the simple `rate_table` mapping supported audio rates to `DAI_SR`.
- Dependencies/integration: Uses I2C/regmap, DT booleans `maxim,interleave-mode`/`interleave-mode`, optional `vmon-slot-no`/`imon-slot-no`, and ALSA component registration. Probe only sets initial Hi-Z slot config; most behavior is deferred to DAI callbacks.
- Risks/study notes: `.set_fmt()` only accepts consumer-clock mode. More importantly, it computes both `BCI` and `WCI` inversion flags but updates `MAX98926_FORMAT` with mask `MAX98926_DAI_BCI_MASK` only, so word-clock inversion appears to be ignored. Version readback is logged but not validated against `MAX98926_CHIP_VERSION*`.

## `sources/bpf-next/sound/soc/codecs/max98926.h`
- Purpose: Register/bitfield definitions and private state for MAX98926, including PDM/interleave support.
- Important symbols: PDM channel/source bits, DAI format/slot/interleave fields, sense-slot enumerations, boost/ALC/gain control fields, and `struct max98926_priv`.
- Integration role: Supplies all register constants consumed by `max98926.c`, especially for interleave and PDM routing logic.
- Risks/study notes: `MAX98926_REG_CNT` references undefined `MAX98926_R03A_BOOST_LIMITER`, mirroring the MAX98925 header issue. Some call sites also use `*_WIDTH`/`*_SHIFT` names in ways that are easy to misread, so field semantics should be checked against actual register masks rather than names alone.

## `sources/bpf-next/sound/soc/codecs/max98927.c`
- Purpose: Feature-rich ASoC smart-amp driver for MAX98927 with PCM/PDM input support, VI capture outputs, TDM slot programming, brownout/boost defaults, and optional interleave mode.
- Key symbols/config: `max98927_dai_set_fmt`, `max98927_set_clock`, `max98927_dai_hw_params`, `max98927_dai_tdm_slot`, `max98927_dac_event`, `max98927_probe`, and `max98927_slot_config`. Regmap uses 16-bit register addresses with a large reset/default table.
- Dependencies/integration: Depends on I2C, regmap, optional reset GPIO, OF or ACPI ID tables, and ALSA DAPM. Probe performs soft reset, preconfigures boost/brownout/measurement paths, programs VMON/IMON transmit slots, and exposes both playback and capture DAIs.
- Risks/study notes: Clocking and routing are split between PCM and PDM paths; `.set_fmt()` enables one and disables the other. Interleave mode changes IVADC sample-rate handling in `.hw_params()`. The probe writes several registers that look like readback/status-oriented addresses, so datasheet cross-checking matters for any behavioral changes.

## `sources/bpf-next/sound/soc/codecs/max98927.h`
- Purpose: Register map, bitfields, and `struct max98927_priv` for the MAX98927 driver.
- Important symbols: PCM RX/TX enable bits, PCM format/master/rate fields, PDM/measurement/boost/brownout bits, global reset/shutdown controls, and per-device state such as slot numbers, `provider`, `iface`, `interleave_mode`, and `tdm_mode`.
- Integration role: Defines the hardware contract used throughout `max98927.c`, including VI slot routing and master-clock rate selection.
- Risks/study notes: `MAX98927_DRE_EN_SHIFT` is defined as `0x1`, while `MAX98927_DRE_CTRL_DRE_EN` is bit 0; since the control code uses the shift constant, the visible mixer may target the wrong bit. This header’s PCM format constants are unshifted field values, unlike `max98520.h`, so code patterns are not interchangeable across drivers.

## `sources/bpf-next/sound/soc/codecs/mc13783.c`
- Purpose: ASoC codec driver for the MC13783 PMIC audio block, covering both the stereo DAC and voice codec, with either synchronous or asynchronous SSI wiring depending on platform topology.
- Key symbols/config: Separate hw_params, fmt, sysclk, and TDM-slot handlers for DAC, codec, and sync mode (`mc13783_pcm_hw_params_*`, `mc13783_set_fmt_*`, `mc13783_set_sysclk_*`, `mc13783_set_tdm_slot_*`). `mc13783_probe` writes hardware reset values and selects which SSI port feeds each block.
- Dependencies/integration: This is a platform driver layered on the `mc13xxx` MFD, using parent regmap/register helpers rather than I2C. Platform data or a child OF node named `codec` supplies `adc-port` and `dac-port`, and registration chooses either one full-duplex DAI or separate playback/capture DAIs.
- Risks/study notes: Voice-codec capture only supports 8/16 kHz; stereo DAC playback supports a wider rate set. The serial-format bit naming is hardware-specific: e.g. `NB_NF` ends up setting `AUDIO_BCL_INV`, so this code should be read as “register encoding” rather than generic polarity intuition.

## `sources/bpf-next/sound/soc/codecs/mc13783.h`
- Purpose: Small public header for MC13783 clock IDs and DAI IDs.
- Important symbols: `MC13783_CLK_CLIA`, `MC13783_CLK_CLIB`, `MC13783_ID_STEREO_DAC`, `MC13783_ID_STEREO_CODEC`, and `MC13783_ID_SYNC`.
- Integration role: Provides the small ABI between board/machine code and `mc13783.c` for selecting clock source and identifying which DAI path is being configured.
- Risks/study notes: Almost all hardware register definitions live in `mc13783.c`, not here, so this header is intentionally minimal and only exposes values that higher-level code is expected to reference.
