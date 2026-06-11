## `sources/bpf-next/sound/soc/codecs/sta529.c`
- Purpose: I2C ASoC codec driver for the STA529, exposing one stereo playback/capture DAI plus basic mixer controls and power-state handling.
- Key symbols: register defines for `STA529_*`; `sta529_reg_defaults`; `sta529_hw_params()` maps sample width/rate into serial-port and misc frequency bits; `sta529_set_dai_fmt()` programs serial input format; `sta529_set_bias_level()` drives standby/mute/clock bits.
- Dependencies: Linux I2C, `regmap`, ASoC component/DAI APIs, DAPM bias transitions.
- Integration role: a leaf codec driver registered through `module_i2c_driver()`, matched by I2C ID `"sta529"` or DT compatible `"st,sta529"`.
- Risks: `sta529_set_dai_fmt()` only updates `STA529_S2PCFG0`, so visible format programming is playback-side only; capture-side format bits are not touched here. `sta529_hw_params()` hardcodes narrow rate buckets and rejects anything outside the listed groups. No explicit volatile/writeable reg filtering beyond readability.
- Study notes: the driver is small and centered on ALSA callbacks plus regmap defaults; the interesting part is how ALSA PCM params are collapsed into the codec’s few packed control fields.

## `sources/bpf-next/sound/soc/codecs/stac9766.c`
- Purpose: ASoC support for the STAC9766 AC97 codec, including analog audio and IEC958/SPDIF playback.
- Key symbols: AC97 vendor constants, `stac9766_reg_defaults`, many AC97 mixer controls/enums, `ac97_analog_prepare()` and `ac97_digital_prepare()` for VRA/SPDIF setup, `stac9766_component_probe()` creating the AC97/regmap bridge.
- Dependencies: AC97 core (`snd_ac97`), `regmap_ac97`, ASoC platform-component registration, AC97 register definitions from ALSA headers.
- Integration role: platform codec driver named `"stac9766-codec"` with two DAIs: `"stac9766-hifi-analog"` and `"stac9766-hifi-IEC958"`.
- Risks: resume relies on `snd_ac97_reset()` with exact vendor ID matching, so probe/resume is strict about codec identity. Digital and analog preparation paths directly rewrite AC97 extended-status bits, so concurrent assumptions from a machine driver would matter.
- Study notes: this file is a straightforward AC97-era driver: lots of control exposure, minimal DSP logic, and prepare-time rate programming through standard AC97 registers.

## `sources/bpf-next/sound/soc/codecs/sti-sas.c`
- Purpose: ASoC codec wrapper for STMicroelectronics SAS audio hardware, covering one SPDIF output path and one analog DAC path backed by syscon registers.
- Key symbols: `STIH407_AUDIO_GLUE_CTRL`, `STIH407_AUDIO_DAC_CTRL`, custom regmap accessors `sti_sas_read_reg()`/`sti_sas_write_reg()`, `sti_sas_init_sas_registers()`, `sti_sas_prepare()` MCLK:FS checks, SPDIF trigger gating in `sti_sas_spdif_trigger()`.
- Dependencies: syscon regmap lookup, custom `devm_regmap_init()` bus-less regmap, ASoC DAPM widgets/routes, DT compatible `"st,stih407-sas-codec"`.
- Integration role: platform codec driver that bridges SoC sysconf registers into an ASoC component with two DAIs.
- Risks: `sti_sas_prepare()` divides stored `mclk` by runtime rate and assumes `set_sysclk()` ran first; unset clocks leave `mclk == 0` and force failure. The analog DAI ops pointer is patched at probe time through global `sti_sas_dai[]`, so this file assumes a single probe-time configuration model.
- Study notes: the unusual part is the “virtual” regmap over syscon rather than direct I2C/SPI hardware, plus explicit clock-ratio validation before stream start.

## `sources/bpf-next/sound/soc/codecs/tas2552.c`
- Purpose: ASoC driver for TI TAS2552 mono amplifier with PLL setup, TDM/I2S formatting, runtime PM, regulators, GPIO enable, and simple DAPM routing.
- Key symbols: `tas2552_data`, `tas2552_setup_pll()`, `tas2552_hw_params()`, `tas2552_set_dai_fmt()`, `tas2552_set_dai_sysclk()`, `tas2552_set_dai_tdm_slot()`, runtime PM callbacks, and DAPM post-event `tas2552_post_event()`.
- Dependencies: I2C regmap, regulator bulk APIs, optional enable GPIO, ASoC DAI/component/DAPM, `sound/tas2552-plat.h`, DT binding clock IDs.
- Integration role: registers one `"tas2552-amplifier"` DAI with playback and capture streams and exposes mixer controls for gain and DIN source.
- Risks: `tas2552_set_dai_tdm_slot()` rejects masks unless `__fls(tx_mask) == __ffs(tx_mask) + 1`, which accepts exactly two adjacent bits and rejects a single active slot. PLL setup contains multi-step fallback logic that silently swaps clock source when input frequency is out of the documented range.
- Study notes: this driver is mostly about serial-port framing and PLL synthesis. The power model is split between runtime PM, regulators, GPIO enable, and software-shutdown bits.

## `sources/bpf-next/sound/soc/codecs/tas2552.h`
- Purpose: register map and bitfield definitions consumed by `tas2552.c`.
- Key symbols: register addresses `TAS2552_*`, CFG/PLL/TDM masks, output-data selectors, PDM clock selectors, and helper macros like `TAS2552_PLL_D_UPPER()` / `TAS2552_PLL_D_LOWER()`.
- Dependencies: generic kernel bit macros only; no code.
- Integration role: ABI-like contract between the driver and device register layout.
- Risks: several masks encode shifted values directly, so callers must avoid double-shifting. The header exposes no typed enums, so wrong clock-ID use is easy unless paired with the platform header/constants.
- Study notes: read this beside `tas2552_setup_pll()` and the DAI-format functions; most driver logic is just composition of these constants.

## `sources/bpf-next/sound/soc/codecs/tas2562.c`
- Purpose: TI TAS2562/TAS2564/TAS2110 smart-amp ASoC driver with TDM slot setup, sample-rate/bit-width programming, power-state control, DAPM routes, and digital volume control.
- Key symbols: `tas2562_data`, `float_vol_db_lookup[]`, `tas2562_set_samplerate()`, `tas2562_set_dai_tdm_slot()`, `tas2562_set_bitwidth()`, `tas2562_update_pwr_ctrl()`, `tas2562_volume_control_put()`, model-specific component drivers for TAS2110 vs TAS2562/TAS2564.
- Dependencies: I2C regmap, optional shutdown GPIO, ASoC DAI/component/DAPM, DT properties `ti,imon-slot-no` and `ti,vmon-slot-no`.
- Integration role: one `"tas2562-amplifier"` DAI reused across three compatibles, with the TAS2110 variant omitting IV-sense widgets.
- Risks: `tas2562_probe()` calls `tas2562_parse_dt(data)` and ignores its return value, so visible `-EPROBE_DEFER` or validation failures are dropped. In `tas2562_parse_dt()`, the deprecated `"shut-down"` GPIO path unconditionally sets `sdz_gpio = NULL` after the lookup block, so a successfully acquired legacy GPIO is discarded.
- Study notes: the file is mostly a model-shared transport/power driver. The DVC control writes a 32-bit coefficient across four registers instead of using a simple linear gain register.

## `sources/bpf-next/sound/soc/codecs/tas2562.h`
- Purpose: register and field definitions for TAS2562/TAS2564/TAS2110.
- Key symbols: paged-register helper `TAS2562_REG(page, reg)`, TDM config fields, power-state constants, DVC register addresses, and VSENSE/ISENSE slot/power masks.
- Dependencies: generic bit macros only.
- Integration role: shared hardware description for all model variants in `tas2562.c`.
- Risks: several power/sense macros are bit numbers rather than bit masks; callers must wrap them correctly when needed.
- Study notes: the header is compact but central; almost every control path in `tas2562.c` is a `snd_soc_component_update_bits()` using these masks.

## `sources/bpf-next/sound/soc/codecs/tas2764-quirks.h`
- Purpose: compile-time quirk catalog for TAS2764, especially Apple-specific register sequences and a special shutdown transition helper.
- Key symbols: quirk bit definitions such as `TAS2764_NOISE_GATE_DISABLE`, static `reg_sequence` arrays, `ENABLED_APPLE_QUIRKS`, `tas2764_do_quirky_pwr_ctrl_change()`, and `tas2764_quirk_init_sequences[]`.
- Dependencies: `regmap_multi_reg_write()`, `snd_soc_component_*` helpers, and `struct tas2764_priv` from `tas2764.c`.
- Integration role: included directly into `tas2764.c`; not a standalone interface.
- Risks: `ENABLED_APPLE_QUIRKS` is a fixed compile-time bitmask in visible code, not board-specific runtime policy. `tas2764_do_quirky_pwr_ctrl_change()` always performs a final `update_bits()` after the shutdown-dance block, which can overwrite an earlier error return and duplicates the power-control write.
- Study notes: this is effectively board/firmware archaeology encoded as register scripts; comments flag several sequences as unknown.

## `sources/bpf-next/sound/soc/codecs/tas2764.c`
- Purpose: full TAS2764/SN012776 smart-amplifier driver with TDM audio, IV sense routing, Apple quirk application, IRQ fault reporting, hwmon temperature exposure, and power management.
- Key symbols: `tas2764_priv`, `tas2764_irq()`, `tas2764_reset()`, `tas2764_update_pwr_ctrl()`, `tas2764_mute()`, `tas2764_set_fmt()`, `tas2764_set_dai_tdm_slot()`, `tas2764_set_dai_tdm_idle()`, `tas2764_apply_init_quirks()`, hwmon helpers, and the SN012776 BOP preset table.
- Dependencies: I2C regmap with paged addressing, optional reset/shutdown GPIOs, hwmon, threaded IRQs, DT compatibles `"ti,tas2764"` / `"ti,sn012776"`, plus the included quirk header.
- Integration role: registers one `"tas2764 ASI1"` DAI and exposes both playback audio and capture monitor lanes.
- Risks: `tas2764_parse_dt()` accepts IV-sense slot values without the `v_sense > i_sense` validation seen in some related drivers. The mute path intentionally sequences active/mute/shutdown with sleeps; any caller assuming a single register flip would miss those timing requirements.
- Study notes: this is the richest of the single-chip TI drivers here: it combines normal codec control with fault telemetry, temperature reporting, and vendor-specific workaround sequences.

## `sources/bpf-next/sound/soc/codecs/tas2764.h`
- Purpose: TAS2764 register map, page helper, and bitfield definitions.
- Key symbols: `TAS2764_REG()`, `TAS2764_PWR_CTRL_*`, TDM config masks, interrupt and fault registers, temperature register, SDOUT Hi-Z registers, and BOP/HPF-related definitions.
- Dependencies: generic bit macros only.
- Integration role: consumed by both `tas2764.c` and `tas2764-quirks.h`.
- Risks: mixed use of mask-style and shift-style macros requires careful pairing with `update_bits()` callers. The header also exposes undocumented `0xfdxx`/hidden-page usage indirectly through the quirk code.
- Study notes: for audio-path behavior, focus on `PWR_CTRL`, `TDM_CFG*`, and `SDOUT_HIZ_*`; for diagnostics, the interrupt and `TEMP` registers matter.

## `sources/bpf-next/sound/soc/codecs/tas2770.c`
- Purpose: TAS2770 smart-amplifier driver with TDM audio, optional IV-sense/PDM transmit setup, DAPM-controlled sensor power transitions, suspend/resume, and hwmon temperature reporting.
- Key symbols: `tas2770_reset()`, `tas2770_update_pwr_ctrl()`, `sense_event()`, `tas2770_set_ivsense_transmit()`, `tas2770_set_pdm_transmit()`, `tas2770_set_fmt()`, `tas2770_set_dai_tdm_slot()`, `tas2770_set_dai_tdm_idle()`, hwmon readers.
- Dependencies: I2C regmap, optional reset/shutdown GPIOs, DT properties `ti,imon-slot-no`, `ti,vmon-slot-no`, `ti,pdm-slot-no`, ASoC DAPM/DAI, hwmon.
- Integration role: single `"tas2770 ASI1"` DAI with playback and monitor capture, plus user-facing gain controls.
- Risks: `tas2770_set_dai_tdm_idle()` ignores `tx_mask` and only changes global SDOUT idle behavior. IV/VSENSE enablement requires a shutdown round-trip via `sense_event()`, so sequencing is significant if machine drivers toggle sense after playback has started.
- Study notes: compared with TAS2764/TAS2780, this file gives more explicit handling for PDM/IV-sense transmit lanes and more detailed hwmon temperature math.

## `sources/bpf-next/sound/soc/codecs/tas2770.h`
- Purpose: register/bit definitions for TAS2770.
- Key symbols: `TAS2770_REG()`, playback config regs, TDM config regs 0-7, interrupt status/mask regs, temperature/VBAT regs, SDOUT pulldown bits, and `struct tas2770_priv`.
- Dependencies: generic bit macros and forward declarations from included kernel headers.
- Integration role: shared contract for `tas2770.c`.
- Risks: several macro names contain spelling inconsistencies such as `RSING`/`FALING`; callers must use the exact provided symbols. `struct tas2770_priv` lives in the header, so it is part of the internal compile-time API for the driver implementation.
- Study notes: unlike the TAS25xx/TAS27xx headers above, this one also carries the driver-private struct definition, not just register metadata.

## `sources/bpf-next/sound/soc/codecs/tas2780.c`
- Purpose: simpler TAS2780 smart-amp driver with reset, power control, TDM slot/rate/format programming, and IV-sense slot configuration.
- Key symbols: `tas2780_reset()`, `tas2780_set_bitwidth()`, `tas2780_set_samplerate()`, `tas2780_set_fmt()`, `tas2780_set_dai_tdm_slot()`, `tas2780_codec_probe()` enabling `TAS2780_IC_CFG`.
- Dependencies: I2C regmap, optional reset GPIO, DT sense-slot properties, ASoC DAI/component/DAPM.
- Integration role: registers one `"tas2780 ASI1"` DAI; audio path is directly `"ASI1 Sel" -> OUT` with no explicit DAC widget.
- Risks: rate support is only 44.1/48/88.2/96 kHz in visible code. The mute callback directly writes `PWR_CTRL` without tracking a separate powered/unmuted state machine, so behavior is simpler but less expressive than TAS2764/TAS2770.
- Study notes: this file is a stripped-down member of the TI smart-amp family; it is useful as a reference for the minimum common pattern.

## `sources/bpf-next/sound/soc/codecs/tas2780.h`
- Purpose: TAS2780 register and bitfield definitions.
- Key symbols: `TAS2780_REG()`, `PWR_CTRL`, `DVC`, `CHNL_0`, `TDM_CFG0-6`, and `IC_CFG` enable bits.
- Dependencies: generic bit macros only.
- Integration role: companion header for `tas2780.c`.
- Risks: the interface-selection bits in `TAS2780_TDM_CFG2` distinguish I2S/left/right-justified framing, but the driver only uses the I2S and left-justified values visibly.
- Study notes: nearly all runtime behavior in `tas2780.c` is encoded through these masks; there is no separate platform header.

## `sources/bpf-next/sound/soc/codecs/tas2781-comlib-i2c.c`
- Purpose: common I2C transport/helpers for TAS2563/TAS2781 multi-device drivers, including shared-regmap address switching, register helpers, firmware request bootstrap, reset, and generic volume put/get helpers.
- Key symbols: `tasdevice_change_chn_book()`, `tasdev_chn_switch()`, `tasdevice_dev_update_bits()`, `tasdevice_init()`, `tascodec_init()`, and exported mixer helpers such as `tasdevice_amp_putvol()` / `tasdevice_digital_putvol()`.
- Dependencies: I2C, regmap with page-window configuration, GPIO reset, CRC8 setup, firmware async loading, `struct tasdevice_priv` from `<sound/tas2781.h>`.
- Integration role: exported GPL symbols for higher-level TAS2781 HDA/ASoC drivers; it centralizes bus/register access and initialization.
- Risks: channel switching mutates `i2c_client->addr` at runtime and relies on a shared regmap plus explicit page reset; concurrency must be externally serialized. The volume put helpers return `0` when every device write failed and `1` otherwise, which hides real write errors from the usual ALSA “negative errno on failure” convention.
- Study notes: this file is transport glue, not policy. The interesting pattern is “one regmap, many device addresses,” with book/page tracking kept per channel.

## `sources/bpf-next/sound/soc/codecs/tas2781-comlib.c`
- Purpose: common non-bus-specific helpers for TAS2781-family firmware/device access and teardown.
- Key symbols: exported `tasdevice_dev_read()`, `tasdevice_dev_bulk_read()`, `tasdevice_dev_write()`, `tasdevice_dev_bulk_write()`, plus cleanup helpers `tasdevice_dsp_remove()` and `tasdevice_remove()`.
- Dependencies: regmap access delegated through `tasdevice_priv->change_chn_book`, kernel memory allocation/free, firmware/container structs from `<sound/tas2781.h>`.
- Integration role: shared library layer used by the I2C common code and firmware parser/loader.
- Risks: `tasdevice_dev_bulk_read()` logs invalid channel numbers but does not set `ret = -EINVAL` in the visible error branch, so callers can receive a false-success `0`. Cleanup paths are split across several functions and assume callers pair them correctly.
- Study notes: most of the file is exported primitives plus recursive freeing of parsed firmware structures.

## `sources/bpf-next/sound/soc/codecs/tas2781-fmwlib.c`
- Purpose: firmware/calibration/RCA parser and loader for TAS2781-family devices, including version-dependent DSP binary parsing, block execution, CRC handling, calibration application, and profile/program/config switching.
- Key symbols: large block-type constant set; mapping tables for PPC versions; `tasdevice_rca_parser()`, `tasdevice_dsp_parser()`, `tas2781_load_calibration()`, `tasdevice_process_block()`, `tasdevice_select_cfg_blk()`, `tasdevice_select_tuningprm_cfg()`, checksum helpers for YRAM/PRAM, and calibration helpers like `tas2781_cali_preproc()`.
- Dependencies: request_firmware, CRC8, unaligned access helpers, regmap-backed callbacks stored in `tasdevice_priv`, and TAS2781 structure definitions from `<sound/tas2781.h>`.
- Integration role: exported `SND_SOC_TAS2781_FMWLIB` symbols used by higher-level TAS2781 drivers to parse TI binary formats and push program/config/calibration data to one or more amps.
- Risks: parser complexity is high and heavily version-switched. A visible bug is in `fw_parse_variable_header_kernel()`: config sizes are filled in a loop bounded by `nr_programs`, not `nr_configurations`. Another visible issue is `tasdevice_select_tuningprm_cfg()` computing `status` but returning `prog_status`, so part of its load result is lost.
- Study notes: this is the core of the TAS2781 stack. The main things to track are: which firmware format path was selected, how block types map to device indices, and when calibration data is overlaid after config loads.
