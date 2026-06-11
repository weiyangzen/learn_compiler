## `sources/bpf-next/sound/soc/codecs/tda7419.c`
- Purpose: ASoC I2C driver for the ST `tda7419` audio processor, exposing mixer/volume/tone controls plus DAPM routing for source selection, mixing, rear output, and subwoofer output.
- Important symbols/config: register/bit defines for the full 0x00-0x11 map; `tda7419_regmap_config` uses 8-bit reg/val, `REGCACHE_RBTREE`, and declares every register unreadable; custom `tda7419_vol_control` plus `tda7419_vol_get/put` implement signed/inverted volume semantics for unusual register encodings.
- Dependencies/integration: integrates through `regmap`, `snd_soc_component`, `snd_kcontrol_new`, and DAPM widgets/routes; probe allocates private data, initializes regmap, force-writes power-on defaults, then registers a component with controls only (no DAI).
- Risks/study notes: software reads depend on regcache coherence because `readable_reg()` always returns false; probe does not check `regmap_write()` return values in the reset loop; `soc_sub_enable_switch_controls` uses `TDA7419_MIX_ENABLE` instead of `TDA7419_SUB_ENABLE`, which looks like a likely bit-selection bug; the driver is mixer-centric and assumes no out-of-band register changes.

## `sources/bpf-next/sound/soc/codecs/tfa9879.c`
- Purpose: ASoC driver for the NXP `TFA9879` amplifier, handling serial format/rate programming, mute control, basic tone/volume controls, and a minimal playback DAPM graph.
- Important symbols/config: `tfa9879_hw_params()` maps PCM rates and widths to `TFA9879_I2S_FS_*` and `TFA9879_I2S_SET_*`; `tfa9879_set_fmt()` supports only codec-slave clocking and chooses I2S/left-justified/right-justified modes; reg defaults in `tfa9879_regs[]` seed regcache and are replayed at probe.
- Dependencies/integration: depends on `tfa9879.h` for register layout, uses `regmap` with 16-bit values, exposes one DAI (`tfa9879-hifi`) for stereo playback up to 96 kHz, and registers ALSA controls/DAPM widgets on the component.
- Risks/study notes: only `SND_SOC_DAIFMT_CBC_CFC` is accepted; `update_bits()` results are mostly ignored in runtime ops; the reset/default loop in probe ignores individual write failures; the driver models a stereo digital input but only a single `LINEOUT` sink, so channel routing semantics are intentionally simplified.

## `sources/bpf-next/sound/soc/codecs/tfa9879.h`
- Purpose: register map and bitfield ABI for `tfa9879.c`.
- Important symbols/config: defines all device registers `0x00-0x15` plus masks/shifts for serial interface, EQ, DRC, bass/treble, volume, mute, and status reporting.
- Dependencies/integration: consumed directly by `tfa9879.c` for `reg_default` initialization, `update_bits()` masks, mixer definitions, and DAI format/rate programming.
- Risks/study notes: this header is the single source of truth for on-wire register semantics; mistakes here silently corrupt runtime control behavior because the C driver does very little defensive validation beyond enum/rate matching.

## `sources/bpf-next/sound/soc/codecs/tfa989x.c`
- Purpose: ASoC I2C driver for several TFA989x revisions (`9890/9895/9897`), with revision-specific init sequences and an explicit “DSP bypass” mode to use the amplifier without proprietary DSP firmware.
- Important symbols/config: `struct tfa989x_rev` selects `init()` by OF match data; `tfa989x_dsp_bypass()` clears DSP-related routing and configures direct I2S input; `tfa989x_find_sample_rate()` and `tfa989x_hw_params()` program sample-rate bits only for 8-48 kHz/16-bit playback.
- Dependencies/integration: uses regulator `vddd`, optional `rcv` GPIO, `regmap` with writeable/volatile filters, one playback DAI, and revision-specific probe logic driven only by OF match data.
- Risks/study notes: the driver intentionally bypasses undocumented CoolFlux DSP functionality, so volume/speaker optimization features are absent by design; hidden-register magic in `tfa9890_init()` is opaque and revision-sensitive; the `Mode` control is added for `TFA9897` even if the optional `rcv` GPIO is absent, which makes GPIO-backed mode switching worth auditing; no non-OF device ID table is present.

## `sources/bpf-next/sound/soc/codecs/tlv320adc3xxx.c`
- Purpose: full-featured ASoC capture driver for TI `TLV320ADC3001/3101`, covering clocking/PLL setup, analog and digital input routing, AGC/dither/filter controls, and a GPIO/MICBIAS gpiolib bridge.
- Important symbols/config: paged register model via `ADC3XXX_REG()` and `adc3xxx_ranges`; large `adc3xxx_defaults[]` includes page-4 miniDSP coefficient memory; `adc3xxx_divs[]` drives PLL/bypass clock selection; `adc3xxx_snd_controls[]` exposes AGC, PGA, attenuation, fine gain, and raw filter coefficient controls.
- Dependencies/integration: depends on DT bindings (`dt-bindings/sound/tlv320adc3xxx.h`), `clk`, reset GPIO, regmap paging, DAPM, and gpiolib; runtime `hw_params()` mutates DAPM routes depending on PLL usage and master/slave mode; probe registers a capture-only DAI and optional GPIO chip.
- Risks/study notes: driver currently requires MCLK even though the hardware can run from BCLK; GPIO input mode is acknowledged in DT parsing but not implemented; many setup writes in GPIO init paths ignore return values; raw coefficient controls write two bytes per coefficient without transaction-level rollback, so partial updates are possible on errors.

## `sources/bpf-next/sound/soc/codecs/tlv320adcx140.c`
- Purpose: ASoC driver for TI `TLV320ADCx140` multi-channel ADCs, with regulator/reset sequencing, configurable GPIO/GPO/GPI/PDM properties, channel routing, DRE/AGC controls, and runtime phase-calibration state.
- Important symbols/config: `adcx140_reg_defaults[]`, writable register table, and page-window regmap define device access; `adcx140_pwr_ctrl()` gates ADC/PLL/bias power and applies `phase_calib_on`; `adcx140_set_dai_fmt()` handles I2S/left-justified/DSP modes; `adcx140_configure_gpio()` and `adcx140_configure_gpo()` consume firmware properties.
- Dependencies/integration: depends on `tlv320adcx140.h`, bulk supplies `avdd/iovdd`, optional `areg`, optional reset GPIO, DAPM bias transitions, and one capture DAI with up to `ADCX140_MAX_CHANNELS`.
- Risks/study notes: `set_tdm_slot()` validates only a contiguous low-bit `tx_mask` and slot width, but ignores `rx_mask`, `slots`, and actual per-slot channel programming; `hw_params()` programs only word length, not sample rate or clock tree; power-state transitions rely on bias-level sequencing, so boards that never enter `STANDBY`/`OFF` are worth reviewing carefully.

## `sources/bpf-next/sound/soc/codecs/tlv320adcx140.h`
- Purpose: register/mask/format definition header for the ADCX140 family driver.
- Important symbols/config: defines page-0 register addresses, supported PCM rates/formats, mic-bias/vref enumerations, power-control masks, TDM offset fields, and GPIO/GPO/GPI property sizing constants.
- Dependencies/integration: used throughout `tlv320adcx140.c` for regmap defaults, DAI formatting, property validation, and power/clock programming.
- Risks/study notes: this header encodes most hardware ABI assumptions; several driver validations are range-based only, so incorrect constants here would propagate broadly into DT parsing and register programming.

## `sources/bpf-next/sound/soc/codecs/tlv320aic23-i2c.c`
- Purpose: thin I2C transport wrapper for the common `tlv320aic23` codec logic.
- Important symbols/config: `tlv320aic23_i2c_probe()` verifies `I2C_FUNC_SMBUS_BYTE_DATA`, builds a regmap from exported `tlv320aic23_regmap`, then delegates to `tlv320aic23_probe()`.
- Dependencies/integration: depends on `tlv320aic23.h` and the shared core in `tlv320aic23.c`; registers OF and I2C IDs and nothing else.
- Risks/study notes: transport-specific behavior is intentionally minimal; if probe fails, the only local causes are missing SMBus byte-data support or regmap creation failure.

## `sources/bpf-next/sound/soc/codecs/tlv320aic23-spi.c`
- Purpose: thin SPI transport wrapper for the shared `tlv320aic23` core.
- Important symbols/config: `aic23_spi_probe()` forces `SPI_MODE_0`, runs `spi_setup()`, creates a SPI regmap using `tlv320aic23_regmap`, then calls common probe.
- Dependencies/integration: depends on `tlv320aic23.h` and `tlv320aic23.c`; exposes only a `spi_driver`.
- Risks/study notes: no device-id/OF match table is provided here, so matching relies on board setup and driver naming; all codec behavior lives in the common core.

## `sources/bpf-next/sound/soc/codecs/tlv320aic23.c`
- Purpose: common ASoC codec implementation for TI `TLV320AIC23`, including regmap defaults, mixer controls, DAPM graph, sample-rate synthesis, DAI formatting, and shared probe entrypoints for I2C/SPI frontends.
- Important symbols/config: exported `tlv320aic23_regmap`; custom sidetone control conversion in `snd_soc_tlv320aic23_{get,put}_volsw()`; `find_rate()`/`set_sample_rate_control()` derive register programming from `mclk`, desired ADC rate, and desired DAC rate; `struct aic23` stores separate requested ADC/DAC rates to reconcile duplex usage.
- Dependencies/integration: consumed by both transport wrappers via `tlv320aic23_probe()`; uses one full-duplex stereo DAI, standard ASoC bias management, and regcache resume sync.
- Risks/study notes: rate programming tolerates approximate matches and couples capture/playback rate decisions through cached `requested_adc/requested_dac`; `set_dai_fmt()` handles format/master mode but not inversion variants; component probe writes several live defaults immediately, including `ACTIVE=1`, so startup state is not “fully idle”.

## `sources/bpf-next/sound/soc/codecs/tlv320aic23.h`
- Purpose: shared register definitions and exported API declarations for the AIC23 core.
- Important symbols/config: declares `tlv320aic23_regmap` and `tlv320aic23_probe()`, register indices, power/DIGT/ANLG bitfields, sample-rate control bits, and helper constants for volume/sidetone ranges.
- Dependencies/integration: used by the core plus both I2C/SPI wrappers; effectively defines the programmer-facing ABI for the codec’s 7-bit register / 9-bit value protocol.
- Risks/study notes: many control semantics in `tlv320aic23.c` depend directly on these constants, especially the sidetone mapping and sample-rate register construction.

## `sources/bpf-next/sound/soc/codecs/tlv320aic26.c`
- Purpose: SPI-only ASoC driver for TI `TLV320AIC26`, with PLL-based clock setup, basic playback/capture controls, simple DAPM, and a sysfs-triggered keyclick debug hook.
- Important symbols/config: `aic26_hw_params()` computes PLL J/D values from `mclk` and selected `fsref`; `aic26_set_fmt()` chooses master/slave and serial format; mixer controls include DAC/ADC gain and keyclick fields; probe resets/powers the codec and creates a `keyclick` sysfs attribute.
- Dependencies/integration: depends on `tlv320aic26.h`, SPI regmap, one full-duplex DAI, and the component-level sysfs attribute for debugging.
- Risks/study notes: `keyclick_store()` uses `update_bits(..., 0x8000, 0x800)`, which does not overlap the mask and looks like a likely trigger bug; `aic26_probe()` hardcodes master mode before later DAI reconfiguration; no regcache policy or explicit remove-time cleanup beyond device lifetime management is present.

## `sources/bpf-next/sound/soc/codecs/tlv320aic26.h`
- Purpose: register addressing and format enums for the AIC26 driver.
- Important symbols/config: `AIC26_PAGE_ADDR()` packs page/offset into the 16-bit register address space; defines page-0/1/2 registers plus enums for fsref divisors, digital data formats, and word lengths.
- Dependencies/integration: used directly by `tlv320aic26.c` for SPI regmap access, mixer definitions, and PLL/audio-control programming.
- Risks/study notes: the unusual packed-address scheme is central to every register access; incorrect page/offset definitions would be catastrophic because the driver does not layer extra access checks on top.

## `sources/bpf-next/sound/soc/codecs/tlv320aic31xx.c`
- Purpose: large multi-variant ASoC driver for TI `AIC31xx/DAC31xx` codecs, covering regulators, reset, IRQ/jack detection, PLL/clock-tree programming, dynamic DAPM topology by variant, and optional DAC3100 coefficient firmware loading.
- Important symbols/config: paged regmap with writable/volatile filters; variant flags in `codec_type` drive extra controls/widgets; `aic31xx_divs[]` is the clocking core; `aic31xx_setup_pll()` selects divider lines and computes BCLK divider; `aic31xx_clock_master_routes()` dynamically adds DAPM routes needed when the codec is I2S clock master; `tlv320dac3100_fw_load()` expects a fixed 153-byte coefficient blob.
- Dependencies/integration: depends on `tlv320aic31xx.h`, regulator bulk APIs, optional reset GPIO, IRQ/jack framework, firmware loader, OF/ACPI/I2C IDs, and two DAI layouts (DAC-only vs ADC+DAC variants).
- Risks/study notes: runtime behavior depends heavily on supplies and regcache state transitions; if PLL input is BCLK, `sysclk` is recomputed as `rate * width * channels`, which ignores wider TDM slot layouts; inexact bitclock generation is only warned about, not rejected; the IRQ path logs/report states but assumes register reads are sufficient to clear sticky conditions; DAC3100 coefficient loading is optional and silent fallback changes DSP behavior materially.

## `sources/bpf-next/sound/soc/codecs/tlv320aic31xx.h`
- Purpose: common register, bitfield, and variant-definition header for the AIC31xx/DAC31xx family.
- Important symbols/config: declares supported PCM formats/rates, variant feature bits (`AIC31XX_STEREO_CLASS_D_BIT`, `AIC31XX_MINIDSP_BIT`, `DAC31XX_BIT`), `enum aic31xx_type`, `struct aic31xx_pdata`, paged register macros, clock-source selectors, power/status bits, interrupt flags, jack-detect fields, and output common-mode voltage encodings.
- Dependencies/integration: used pervasively by `tlv320aic31xx.c` for regmap layout, DAI setup, IRQ decoding, headset reporting, and variant selection.
- Risks/study notes: this header is effectively the family ABI contract; feature-flag composition and paged register numbering directly control which widgets/controls/routes exist at runtime.
