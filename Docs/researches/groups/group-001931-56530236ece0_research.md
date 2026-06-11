## `sources/bpf-next/drivers/iio/adc/ep93xx_adc.c`
- Purpose: simple direct-mode IIO ADC driver for Cirrus EP93xx SoCs; conversion is polled because reading `EP93XX_ADC_RESULT` itself triggers conversion and timing constraints make IRQ mode impractical.
- Key symbols/config: `ep93xx_adc_priv` caches MMIO base, clock, last channel, mutex; `EP93XX_ADC_CH()` defines 8 voltage channels with raw/scale/offset support; `ep93xx_adc_delay()` switches between `usleep_range()` and busy `udelay()` depending on `CONFIG_HIGH_RES_TIMERS`.
- Integration/deps: uses platform MMIO resource, common clock framework, OF match `"cirrus,ep9301-adc"`, and registers an `INDIO_DIRECT_MODE` IIO device.
- Risks/study notes: channel switching requires IRQs disabled around the SW unlock/write sequence; hardcoded settle/conversion delays assume selected clock divisor; busy-wait fallback can burn CPU; channel numbering for channels 5-7 is explicitly arbitrary per comment.

## `sources/bpf-next/drivers/iio/adc/exynos_adc.c`
- Purpose: Samsung/Exynos family ADC driver supporting several register layouts (`v1`, `v2`, s3c64xx variants) behind per-SoC `exynos_adc_data` ops.
- Key symbols/config: `struct exynos_adc_data` carries channel count, PHY/clock needs, data mask, and hardware callbacks; `exynos_read_raw()` serializes manual conversions with a mutex and waits on an IRQ-backed completion; scale comes from `vdd` regulator voltage and resolution mask.
- Integration/deps: depends on platform IRQ/MMIO, clocks (`adc`, optional `sclk`), optional PMU syscon regmap for ADC PHY enable, regulator `"vdd"`, OF compatibles in `exynos_adc_match`, and child population via `of_platform_populate()`.
- Risks/study notes: ISR always reads `ADC_V1_DATX`, so register layout compatibility is assumed across supported versions; timeouts re-run `init_hw()` but do not fully reset software state; suspend disables regulator/clock without unpreparing them, resume only re-enables; raw conversions are single-threaded by mutex because completion/IRQ path would otherwise race.

## `sources/bpf-next/drivers/iio/adc/fsl-imx25-gcq.c`
- Purpose: IIO driver for the i.MX25 Generic Conversion Queue block attached to the TSADC, exposing 8 voltage channels and per-channel scale.
- Key symbols/config: `mx25_gcq_priv` stores regmap, shared parent clock, IRQ completion, optional reference regulators, and cached per-channel reference voltage in mV; `mx25_gcq_setup_cfgs()` programs default queue configs and overrides them from child firmware nodes (`reg`, `fsl,adc-refp`, `fsl,adc-refn`).
- Integration/deps: relies on parent `mx25_tsadc` MFD data for the clock, regmap over MMIO, optional external vref regulators named `vref-yp/xp/ext`, and OF compatible `"fsl,imx25-gcq"`.
- Risks/study notes: conversion path rewrites queue item 0 and waits up to 2s on IRQ completion; external reference voltage is read once during probe and cached, so dynamic regulator changes are not reflected later; queue/IRQ control is serialized with a mutex to prevent register sequence corruption.

## `sources/bpf-next/drivers/iio/adc/gehc-pmc-adc.c`
- Purpose: GE HealthCare PMC ADC I2C driver exposing 16 voltage and 16 current processed channels, where firmware already returns values in mV/mA.
- Key symbols/config: command protocol is tiny (`PMC_ADC_CMD_REQUEST_PROTOCOL_VERSION`, per-channel read command macros); `pmc_adc_fwnode_xlate()` maps firmware references by `(type, channel)` tuple using dt-binding enums.
- Integration/deps: uses bulk-enabled regulators `vdd/vdda/vddio/vref`, optional enabled `"osc"` clock, SMBus byte/word accesses, OF match `"gehc,pmc-adc"`, and I2C ID `"pmc-adc"`.
- Risks/study notes: probe hard-fails unless protocol version byte equals `0x01`; no raw/scale interface is exposed, only `IIO_CHAN_INFO_PROCESSED`; there is no explicit locking, so concurrent I2C reads rely on adapter serialization and device tolerance.

## `sources/bpf-next/drivers/iio/adc/hi8435.c`
- Purpose: SPI driver for Holt HI-8435 threshold detector, exposing 32 boolean voltage inputs plus threshold-change events and a per-channel sensing mode enum.
- Key symbols/config: raw register helpers (`readb/w/l`, `writeb/w`), event mask state in `event_scan_mask/event_prev_val`, threshold caches for GND-open and Supply-open modes, and `hi8435_events[]` defining rising/falling threshold value controls plus enable state.
- Integration/deps: uses SPI, optional reset GPIO, IIO triggered-event infrastructure, debugfs register access, and OF/SPI IDs `"holt,hi8435"` / `"hi8435"`.
- Risks/study notes: comments document a hardware lockup if hysteresis is odd; driver enforces even hysteresis by adjusting paired thresholds; event enable state is software-only and depends on periodic trigger reads of `HI8435_SO31_0_REG`; reset path ignores write failures if GPIO reset is absent.

## `sources/bpf-next/drivers/iio/adc/hx711.c`
- Purpose: bit-banged GPIO driver for HX711 load-cell ADC, supporting direct reads, scale selection via gain, and triggered-buffer capture of two logical channels.
- Key symbols/config: `hx711_gain_to_scale[]` maps gain to pulse count, scale, and source channel; `hx711_cycle()` toggles `PD_SCK` with IRQs disabled to avoid accidental >60us high pulses that reset the chip; `hx711_reset_read()` sequences reset, gain/channel selection, and a 24-bit sample read.
- Integration/deps: depends on GPIOs `sck` and `dout`, regulator `"avdd"` for scale derivation, optional `clock-frequency` property, and IIO triggered buffer support.
- Risks/study notes: raw reads are destructive to chip state and heavily timing-sensitive; scale values are global mutable statics updated at probe, so they are not per-device safe if multiple instances exist; triggered-buffer path stores unsigned 24-bit values after `value ^= 0x800000` instead of explicit sign extension.

## `sources/bpf-next/drivers/iio/adc/imx7d_adc.c`
- Purpose: Freescale i.MX7D ADC driver using IRQ/completion-based single conversions and reporting sample frequency derived from internal timing configuration.
- Key symbols/config: `imx7d_adc_feature` holds pre-divider, averaging count, and `core_time_unit`; `imx7d_adc_channel_set()` maps requested logical channel to one of four hardware channels A-D; scale uses `vref` regulator and fixed 12-bit resolution.
- Integration/deps: uses platform MMIO/IRQ, clock `"adc"`, regulator `"vref"`, OF compatible `"fsl,imx7d-adc"`, debugfs register access, and simple suspend/resume hooks that fully disable/enable hardware.
- Risks/study notes: `read_raw()` masks `chan->channel` with `0x03`, so exposed channels 4-15 alias onto hardware channels 0-3 in this source view; timeout handling is basic and does not reinitialize hardware; power management uses device-managed cleanup plus PM ops, so ordering matters if modified.

## `sources/bpf-next/drivers/iio/adc/imx8qxp-adc.c`
- Purpose: NXP i.MX8QXP ADC driver with runtime PM, FIFO-backed IRQ completion, and per-read reprogramming of trigger/command registers.
- Key symbols/config: `imx8qxp_adc_reg_config()` programs CFG/TCTRL/CMDL/CMDH for a single channel command; `imx8qxp_adc_fifo_config()` sets watermark=1 and enables FIFO watermark interrupts; sample frequency is exposed as `clk_get_rate(adc->clk) / 3`.
- Integration/deps: depends on two clocks (`per`, `ipg`), regulator `"vref"`, runtime PM autosuspend, platform IRQ/MMIO, and OF compatible `"nxp,imx8qxp-adc"`.
- Risks/study notes: `pm_runtime_get_sync()` / `put_sync_autosuspend()` return values are ignored in read/debug paths; FIFO count is read from `FCTRL`, not a dedicated status register, so field interpretation is critical; probe uses non-devm `iio_device_register()` and manual unregister in remove.

## `sources/bpf-next/drivers/iio/adc/imx93_adc.c`
- Purpose: NXP i.MX93 ADC driver with explicit calibration, runtime PM, one-shot normal conversions, and IRQ/completion signaling.
- Key symbols/config: power control via `IMX93_ADC_MCR`, calibration flow in `imx93_adc_calibration()`, channel masking in `IMX93_ADC_NCMR0`, and result fetch from `PCDRn`; scale uses `vref`, sample frequency uses `ipg_clk`.
- Integration/deps: requires the third platform IRQ (`platform_get_irq(..., 2)`), `ipg` clock, `vref` regulator, OF compatible `"nxp,imx93-adc"`, and runtime PM autosuspend.
- Risks/study notes: calibration can block up to 2 minutes in probe; `pm_runtime_get_sync()` errors are not checked in reads; IRQ handler treats unexpected bits as `IRQ_NONE` after clearing/logging, which can complicate shared-interrupt diagnosis.

## `sources/bpf-next/drivers/iio/adc/ina2xx-adc.c`
- Purpose: IIO driver for TI INA219/220/226/230/231/236 current/power monitors, exposing raw/scale/int-time/oversampling/hardware-gain controls plus buffered polling.
- Key symbols/config: `ina2xx_config[]` captures per-chip LSBs and calibration constants; config setters translate user values to register bitfields; buffered mode is implemented by a kernel thread that polls at `SAMPLING_PERIOD()` and optionally resynchronizes using conversion-ready flags.
- Integration/deps: uses regmap over I2C, OF/I2C matching, optional DT `shunt-resistor`, sysfs attrs for integration-time availability, `in_shunt_resistor`, and `in_allow_async_readout`, plus kfifo buffer support.
- Risks/study notes: buffer thread timing is heuristic and can intentionally drop samples if it falls behind; `allow_async_readout` bypasses conversion-ready checks and may duplicate/skip conversions; direct configuration writes are blocked while buffers are enabled; chip behavior is split between INA219-specific gain/range handling and INA226/236 averaging semantics.

## `sources/bpf-next/drivers/iio/adc/industrialio-adc.c`
- Purpose: helper library function that allocates and fills `iio_chan_spec` arrays for single-ended ADC channel child nodes discovered from firmware.
- Key symbols/config: `devm_iio_adc_device_alloc_chaninfo_se()` uses `iio_adc_device_num_channels()`, allocates with `devm_kcalloc()`, iterates named child nodes `"channel"`, reads each `reg`, and clones a template `iio_chan_spec` with just `.channel` overridden.
- Integration/deps: exported as `EXPORT_SYMBOL_NS_GPL(..., "IIO_DRIVER")` for other ADC drivers; depends on generic fwnode/property APIs and the public `linux/iio/adc-helpers.h` interface.
- Risks/study notes: helper preserves manifest order from firmware iteration and does not sort channels; it only supports single-ended channel IDs and optional max-ID range checking; it returns `-ENOENT` when no channel nodes exist, which callers must treat distinctly from fatal parse errors.

## `sources/bpf-next/drivers/iio/adc/ingenic-adc.c`
- Purpose: multi-SoC Ingenic JZ47xx ADC driver covering AUX, battery, and touchscreen capture/buffered modes with SoC-specific clock/divider and scale metadata.
- Key symbols/config: `ingenic_adc_soc_data` selects per-SoC channel tables, battery scaling tables, AUX mode availability, and clock-divider init; direct reads go through `ingenic_adc_capture()` which temporarily disables `CMD_SEL`; touchscreen buffered mode uses `ADCMD` programming generated from active scan mask pairs.
- Integration/deps: uses DT compatible data, platform IRQ/MMIO, prepared `adc` clock, fwnode translation for consumer args, and IIO software buffer mode for touch scans.
- Risks/study notes: AUX direct reads are serialized separately with `aux_lock` because AUX channel select is shared state; battery scale may be writable only on SoCs with `battery_vref_mode`; buffer path pushes raw `ADTCH` words and assumes scan mask layout in 2-bit pairs, so channel ordering is hardware-specific and worth tracing carefully.

## `sources/bpf-next/drivers/iio/adc/intel_dc_ti_adc.c`
- Purpose: Intel Dollar Cove TI PMIC GPADC driver exposing VBAT plus three temperature-related channels, with calibrated processed VBAT output.
- Key symbols/config: ADC control bits live in `DC_TI_ADC_CNTL_REG`; `dc_ti_adc_sample()` follows documented timing by separating ADC enable, channel select, 25us delay, then start; VBAT processed conversion applies zero-scale error and gain-error corrections from `DC_TI_VBAT_ZSE_GE_REG`.
- Integration/deps: platform child of `intel_soc_pmic`, using parent regmap and IRQ, plus default IIO consumer maps for `"chtdc_ti_battery"`.
- Risks/study notes: only VBAT supports scale/processed output; BATTEMP requires enabling external bias and waiting 35ms before conversion; wait queue timeout is 5 seconds per vendor guidance, so stuck hardware can stall callers noticeably.

## `sources/bpf-next/drivers/iio/adc/intel_mrfld_adc.c`
- Purpose: Basin Cove PMIC ADC driver performing single conversions through PMIC request/IRQ registers and exposing 9 mixed-type channels.
- Key symbols/config: `mrfld_adc_requests[]` maps IIO channel index to PMIC ADC request bits; `mrfld_adc_single_conv()` clears pending IRQs, waits for `BCOVE_GPADCREQ_BUSY` to clear, triggers a request with IRQ enable, then reads a 16-bit big-endian result.
- Integration/deps: platform child of Intel PMIC MFD using parent regmap, IRQ, and predefined IIO maps for battery and temperature consumers.
- Risks/study notes: request mapping contains repeated request bits for several logical channels, implying channel semantics are delegated to addressed result registers rather than request ID alone; completion timeout is 1 second; no scale/processed conversion is provided.

## `sources/bpf-next/drivers/iio/adc/lp8788_adc.c`
- Purpose: TI LP8788 MFD ADC driver exposing multiple PMIC internal/external voltage/current/temp channels with fixed per-channel scale factors.
- Key symbols/config: `lp8788_scale[]` holds per-channel micro-unit scaling constants; `lp8788_get_adc_result()` writes `LP8788_ADC_CONF`, polls `LP8788_ADC_DONE` up to five times, then assembles a 12-bit result from two raw bytes.
- Integration/deps: uses LP8788 MFD byte/multibyte accessors, optional platform-provided IIO maps or built-in charger maps, and registers as a direct-mode platform IIO device.
- Risks/study notes: conversion-done polling does not explicitly error if retries expire but the final raw read still occurs; scales are fixed constants with no regulator-based adjustment; channel set comes from `enum lp8788_adc_id` in the MFD headers, so ABI depends on that external definition.

## `sources/bpf-next/drivers/iio/adc/lpc18xx_adc.c`
- Purpose: simple polling-only ADC driver for LPC18xx, intentionally omitting interrupts, DMA, burst mode, and hardware triggers.
- Key symbols/config: cached `cr_reg` stores computed clock divider and power-up bit; `lpc18xx_adc_read_chan()` writes selected channel plus `START_NOW`, then polls `GDR` for `CONV_DONE` and extracts a 10-bit sample.
- Integration/deps: uses enabled input clock, `vref` regulator, platform MMIO, OF compatible `"nxp,lpc1850-adc"`, and devm cleanup helpers to clear the control register and disable the regulator.
- Risks/study notes: timeout window is very short (`3..9` us poll parameters), so clock/divider assumptions are important; no runtime PM or interrupt path exists; scale is tied to regulator voltage read at access time.

## `sources/bpf-next/drivers/iio/adc/lpc32xx_adc.c`
- Purpose: LPC32xx 3-channel ADC driver using completion/IRQ-based single conversions and optional scale support if a `vref` regulator exists.
- Key symbols/config: conversion sequence writes constant-required bits into `SELECT`, triggers with `PDN_CTRL|STROBE`, and waits for ISR to read `VALUE`; two channel tables exist so scale attributes are only exposed when `vref` is present.
- Integration/deps: uses platform MMIO/IRQ, a plain clock gate enabled only during conversion, optional `"vref"` regulator, and OF compatible `"nxp,lpc3220-adc"`.
- Risks/study notes: raw path uses `wait_for_completion()` with no timeout, so missed IRQs can hang callers; probe chooses between scale/no-scale channel arrays at runtime, which is an ABI-visible difference based on regulator presence.

## `sources/bpf-next/drivers/iio/adc/ltc2309.c`
- Purpose: I2C driver for LTC2305/LTC2309 SAR ADCs, exposing both single-ended and differential voltage channels with shared scale.
- Key symbols/config: channel address enums match datasheet table order; `ltc2309_read_raw_channel()` composes the DIN command (`channel`, unipolar, awake), writes it, then reads a 12-bit result from a 16-bit big-endian word.
- Integration/deps: chip-specific `ltc2309_chip_info` selects channel lists for 2-channel and 8-channel parts; optional `vref` regulator is read/enabled at probe, otherwise a fixed 4096mV internal reference is assumed.
- Risks/study notes: differential channels still force `LTC2309_DIN_UNI=1`, so the command encoding deserves datasheet cross-checking; read path converts any negative transfer error into `-EINVAL` rather than returning the original error code.

## `sources/bpf-next/drivers/iio/adc/ltc2471.c`
- Purpose: minimal I2C driver for LTC2471 (single-ended) and LTC2473 (differential) voltage monitors.
- Key symbols/config: `ltc2471_get_value()` reads a raw 16-bit big-endian conversion; scale is fixed to 1.25V reference, doubled for the differential variant; LTC2473 also exposes an offset of `-1250`.
- Integration/deps: direct-mode IIO device chosen by I2C ID only; there is no OF table in this source.
- Risks/study notes: probe performs an initial read as both presence test and first conversion trigger; no timing/settling management is visible, so behavior depends on device auto-conversion semantics.

## `sources/bpf-next/drivers/iio/adc/ltc2485.c`
- Purpose: driver for LTC2485 24-bit delta-sigma ADC with a fixed power-on configuration and explicit conversion-time pacing.
- Key symbols/config: `ltc2485_wait_conv()` enforces the 147ms conversion period using `time_prev`; `ltc2485_read()` receives 4 bytes, right-shifts by 6, and sign-extends bit 24; scale is fixed at 5V over 25 bits including sign.
- Integration/deps: plain I2C direct-mode device using SMBus byte write for initial config and raw I2C reads for data.
- Risks/study notes: conversion timing is entirely software-enforced; there is no configurable rejection/speed mode beyond the hardcoded default; any short read becomes `-EIO`.

## `sources/bpf-next/drivers/iio/adc/ltc2496.c`
- Purpose: SPI front-end for LTC2496 that delegates almost all policy to the shared LTC2497 core.
- Key symbols/config: embeds `ltc2497core_driverdata` first, provides 3-byte DMA-safe TX/RX buffers, and implements `result_and_measure()` by sending `LTC2497_ENABLE | address` and decoding an 18-bit signed result (`- (1 << 17)`).
- Integration/deps: depends directly on `ltc2497core_probe/remove()` and `ltc2497.h`; OF match provides chip info with `resolution = 16`.
- Risks/study notes: `name = NULL` in chip info means the core will use `dev_name()` to preserve ABI; result decoding is SPI-specific and differs from the I2C variant’s resolution-aware formula.

## `sources/bpf-next/drivers/iio/adc/ltc2497-core.c`
- Purpose: shared core for LTC2496/LTC2497-family parts, handling conversion timing, common channel tables, scale, regulator management, and IIO registration.
- Key symbols/config: `ltc2497core_wait_conv()` distinguishes “conversion still running”, “automatic mode data still valid”, and “need to trigger new measure”; `ltc2497core_read()` hides the two-phase “program address then later read result” protocol; common channel table exposes 16 single-ended plus 16 differential combinations.
- Integration/deps: exported namespace symbols `ltc2497core_probe/remove` are consumed by both SPI and I2C wrappers; requires a `vref` regulator and optional platform IIO maps.
- Risks/study notes: core state tracks only one previous address/time, so access is serialized by a mutex and assumes a single conversion context; channel address encoding packs single-ended/differential/sign bits into `.address`, which is central to wrapper correctness.

## `sources/bpf-next/drivers/iio/adc/ltc2497.c`
- Purpose: I2C front-end for LTC2497/LTC2499 using the shared core and device-specific receive-size/result decoding.
- Key symbols/config: `ltc2497_result_and_measure()` reads either 3 or 4 bytes depending on resolution, converts from the chip’s unusual positive-sign-bit format by subtracting `BIT(resolution + 1)`, and writes a new address command when needed.
- Integration/deps: match data selects chip info (`16-bit` LTC2497 or `24-bit` LTC2499), then the driver hands off to `ltc2497core_probe/remove()`.
- Risks/study notes: comment notes address changes after a read likely fail because a new conversion already started, so the shared core’s serialized access pattern is important; wrappers depend on I2C functionality including SMBus byte write.

## `sources/bpf-next/drivers/iio/adc/ltc2497.h`
- Purpose: small shared header defining the LTC2497 core ABI between wrappers and common code.
- Key symbols/config: `LTC2497_ENABLE`, default config, fixed `150ms` conversion time, `ltc2497_chip_info`, and `ltc2497core_driverdata` with `result_and_measure()` callback.
- Integration/deps: declares exported `ltc2497core_probe/remove()` and imports module namespace `"LTC2497"`.
- Risks/study notes: `common_ddata` must stay first in embedding structs for container-of usage in wrappers; timing constant here directly drives read pacing in the core.

## `sources/bpf-next/drivers/iio/adc/max1027.c`
- Purpose: SPI driver for MAX1027/MAX1029/MAX1031/MAX1227/MAX1229/MAX1231 parts, supporting raw reads, triggered buffers, optional EOC IRQ, and optional external `cnvst` trigger integration.
- Key symbols/config: large chip tables define channel counts, realbits, and available scan masks; buffered scans are constrained to `0..N` channel ranges with optional temperature at index 0; `max1027_enable_trigger()` flips the chip between internal start-on-write and external hardware-trigger modes.
- Integration/deps: uses SPI, IIO triggered-buffer APIs, optional IRQ-backed `iio_trigger`, and devicetree/SPI IDs for six chip variants.
- Risks/study notes: scan-mask model intentionally over-reads channels then lets the IIO core filter them; raw reads temporarily claim direct mode and can still depend on IRQ timing quirks noted in comments; scale is hardcoded to 2.5V reference and temperature scale to `1/8`, with no regulator support.

## `sources/bpf-next/drivers/iio/adc/max11100.c`
- Purpose: minimal SPI driver for single-channel MAX11100 16-bit ADC.
- Key symbols/config: `max11100_read_single()` reads three bytes, validates leading zero padding, and returns the final 16-bit big-endian sample; scale is `vref_mV / 2^16`.
- Integration/deps: depends on a required `"vref"` regulator, SPI direct-mode IIO registration, and OF compatible `"maxim,max11100"`.
- Risks/study notes: a dummy regulator returning `-EINVAL` effectively disables scale reads; no buffering, triggering, or conversion control exists, so the chip is assumed to stream a sample on every SPI read.

## `sources/bpf-next/drivers/iio/adc/max1118.c`
- Purpose: SPI driver for MAX1117/MAX1118/MAX1119 dual-channel 8-bit ADCs with raw reads and triggered-buffer capture.
- Key symbols/config: `max1118_read()` uses zero-length SPI transfers and chip-select toggling to emulate the CNVST timing needed to select channel 1 and allow the conversion window; `max1118_get_vref_mV()` chooses a fixed 2.048V/4.096V reference for MAX1117/MAX1119 or an external regulator for MAX1118.
- Integration/deps: uses SPI, optional regulator `"vref"` for MAX1118 only, triggered-buffer setup, OF/SPI IDs.
- Risks/study notes: probe does an initial CH0 read to put the device into a known post-conversion state; triggered handler sequentially reads active channels under a mutex, so timestamps represent a small burst rather than simultaneous sampling.

## `sources/bpf-next/drivers/iio/adc/max11205.c`
- Purpose: SPI driver for MAX11205A/B 16-bit delta-sigma ADCs built on the generic `ad_sigma_delta` helper framework.
- Key symbols/config: chip info only varies by fixed output data rate (`116` or `13` SPS); scale is `vref_mV / 2^15`; `read_raw()` delegates single conversions to `ad_sigma_delta_single_conversion()`.
- Integration/deps: requires `"vref"` regulator, uses `ad_sd_init()` plus `devm_ad_sd_setup_buffer_and_trigger()`, and imports namespace `"IIO_AD_SIGMA_DELTA"`.
- Risks/study notes: channel table exposes only one voltage channel; because `ad_sigma_delta_info.has_registers = false`, all protocol details are expected to be handled by the helper’s registerless mode rather than driver-local code.
