## `sources/bpf-next/drivers/iio/proximity/sx9500.c`
- Purpose: standalone I2C IIO driver for Semtech SX9500 capacitive proximity sensor, exposing 4 proximity channels, threshold events, optional triggered buffering, and suspend/resume handling.
- Important symbols/config: register map constants for IRQ/status/control blocks; `sx9500_data` tracks per-channel users, event state, trigger state, suspend snapshot, and completion for conversion-ready waits; `sx9500_default_regs[]` hard-codes bring-up defaults; sample frequency is encoded via `sx9500_samp_freq_table[]` and `SX9500_SCAN_PERIOD_*`.
- Dependencies/integration: built on `regmap`, `iio_info`, `iio_trigger`, `iio_triggered_buffer`, GPIO reset/interrupt descriptors, ACPI/OF/I2C match tables; `probe()` allocates an IIO device, initializes the chip, optionally wires IRQ+trigger, then registers a triggered buffer and device.
- Risks/study notes: channel/IRQ enablement is refcounted (`sx9500_inc_*`/`dec_*`) to share hardware state across raw reads, buffered capture, and events; raw reads require direct mode and can fall back to timed sleep when no IRQ exists; event direction mapping is based on changed proximity bit state, so consumers should verify semantics against hardware “close/far” signaling; init compensation actively enables all channels briefly and times out if compensation never clears.

## `sources/bpf-next/drivers/iio/proximity/sx_common.c`
- Purpose: reusable Semtech SAR sensor support layer implementing shared IRQ, buffered capture, event handling, channel enable tracking, device init, and common probe flow.
- Important symbols/config: exported `sx_common_events[3]`; IRQ bit definitions assume a common Semtech layout; `sx_common_update_chan_en()` centralizes read/event channel masking; `sx_common_probe()` handles regulators, WHOAMI check, trigger/buffer setup, and IIO registration through chip-specific callbacks.
- Dependencies/integration: depends on `sx_common_chip_info`/`sx_common_ops` from the header, `regmap`, regulators, threaded IRQs, IIO triggers, and chip-specific `ops` such as `read_prox_data`, `wait_for_sample`, `init_compensation`, and `get_default_reg`.
- Risks/study notes: this file assumes IRQ bit ordering is uniform across supported chips; completion reinit happens only in the IRQ path of `sx_common_read_proximity()`, while polled mode uses the chip callback; event IRQ masking is shared across channels and only toggled on first/last event user, so channel bookkeeping correctness is critical.

## `sources/bpf-next/drivers/iio/proximity/sx_common.h`
- Purpose: interface contract for Semtech common SAR support.
- Important symbols/config: `SX_COMMON_REG_IRQ_SRC`, `SX_COMMON_MAX_NUM_CHANNELS`, `sx_common_reg_default`, callback table `sx_common_ops`, chip descriptor `sx_common_chip_info`, and runtime state `sx_common_data`.
- Dependencies/integration: imported by per-chip drivers that want to reuse `sx_common_probe()` and the exported event/read helpers; the header fixes buffer layout and expects chip-specific `iio_channels`/`iio_info`.
- Risks/study notes: `static_assert(SX_COMMON_MAX_NUM_CHANNELS < BITS_PER_LONG)` makes channel bitfields safe in `unsigned long`; `sx_common_data.buffer` is ABI-relevant for triggered buffer layout and timestamp alignment; suspend support is hinted by `suspend_ctrl` but not implemented in this file.

## `sources/bpf-next/drivers/iio/proximity/vcnl3020.c`
- Purpose: I2C IIO driver for Vishay VCNL3020 proximity sensor with raw proximity reads, sampling-frequency control, and threshold interrupts.
- Important symbols/config: register block around `VCNL_COMMAND`, `VCNL_PROXIMITY_RATE`, threshold registers, and `VCNL_ISR`; `vcnl3020_prox_sampling_frequency[][2]` maps device rate indices to IIO `INT_PLUS_MICRO`; `vcnl3020_property` supports optional firmware property programming for LED current.
- Dependencies/integration: uses `regmap`, threaded IRQs, IIO raw/event callbacks, and firmware properties (`vishay,led-current-microamp`); periodic mode is enabled only when threshold events are active.
- Risks/study notes: raw on-demand reads refuse to run while periodic/event mode is active (`-EBUSY`); IRQ handler appears to treat `VCNL_ICR_THRES_EN` as an ISR status bit when checking/clearing interrupts, which is worth validating against the datasheet because enable/status bits are defined in different registers; only one IIO proximity channel is exposed, but pushed event code uses channel index `1`, which looks unusual and should be cross-checked.

## `sources/bpf-next/drivers/iio/proximity/vl53l0x-i2c.c`
- Purpose: I2C IIO driver for ST VL53L0X time-of-flight distance sensor with direct reads and optional triggered buffered streaming.
- Important symbols/config: single-shot/continuous mode registers, GPIO interrupt config, range status/result offsets, and fixed model ID value `0xEE`; `vl53l0x_data` holds supply, reset GPIO, completion, and trigger.
- Dependencies/integration: uses SMBus byte/block operations, optional IRQ, regulator+reset GPIO power sequencing, and IIO triggered buffer APIs; with IRQ present, probe also allocates an IIO trigger and validates ownership.
- Risks/study notes: direct reads clear IRQ after waiting for completion, while buffered mode runs continuous ranging and clears IRQ in the trigger handler; no regmap is used, so register access is explicit SMBus; model ID mismatch only logs and continues; TODO comment notes missing FIFO/continuous-mode controls and no strong sensor-ID gating.

## `sources/bpf-next/drivers/iio/proximity/vl53l1x-i2c.c`
- Purpose: newer ST VL53L1X I2C ToF driver built around regmap, continuous autonomous ranging, IRQ/completion support, and a boot-time configuration blob.
- Important symbols/config: 16-bit register addresses, `vl53l1x_default_config[]` blob from ST’s Ultra Lite Driver, distance mode tables (`short`/`long`), timing-budget lookup tables, oscillator-calibrated inter-measurement programming, and `VL53L1X_RANGE_STATUS_VALID`.
- Dependencies/integration: uses `regmap`, regulator enable, optional reset-controller deassert, optional IRQ plus IIO trigger/buffer; direct reads and buffered reads both consume the same always-running autonomous mode started in `probe()`.
- Risks/study notes: the driver intentionally leaves ranging active for the lifetime of the device, so power/runtime implications depend on system policy; mode/timing budget values are opaque precomputed constants sourced from ST reference code; model ID mismatch is non-fatal; IRQ and polled paths both depend on `gpio_polarity` learned after the config blob is written.

## `sources/bpf-next/drivers/iio/resolver/Kconfig`
- Purpose: Kconfig menu for resolver/synchro IIO drivers.
- Important symbols/config: `AD2S90`, `AD2S1200`, `AD2S1210`; `AD2S1210` additionally selects `REGMAP`, `IIO_BUFFER`, and `IIO_TRIGGERED_BUFFER`.
- Dependencies/integration: all three depend on `SPI`; AD2S1200 and AD2S1210 also require GPIO support or `COMPILE_TEST`; AD2S1210 needs `COMMON_CLK`.
- Risks/study notes: Kconfig help text is straightforward and maps module names to object files; feature selection shows AD2S1210 is the only buffered/event-style resolver driver in this subset.

## `sources/bpf-next/drivers/iio/resolver/Makefile`
- Purpose: build glue for resolver drivers.
- Important symbols/config: `obj-$(CONFIG_AD2S90)`, `obj-$(CONFIG_AD2S1200)`, `obj-$(CONFIG_AD2S1210)`.
- Dependencies/integration: directly matches the Kconfig symbols and module naming.
- Risks/study notes: no composite objects; each config maps 1:1 to a single driver object.

## `sources/bpf-next/drivers/iio/resolver/ad2s1200.c`
- Purpose: simple SPI IIO driver for ADI AD2S1200/1205 resolver-to-digital converters, exposing angle and angular velocity via direct reads.
- Important symbols/config: GPIO-controlled `sample` and `rdvel` lines gate whether the next SPI read returns angle or velocity; `AD2S1200_HZ` fixes SPI clock; `ad2s1200_read_raw()` decodes 12-bit position and signed 12-bit velocity from a 16-bit frame.
- Dependencies/integration: requires SPI plus two GPIOs (`adi,sample`, `adi,rdvel`); registers as `INDIO_DIRECT_MODE` with two channels and shared scale metadata by type.
- Risks/study notes: timing requirements are approximated with `udelay(1)` rather than computed from `AD2S1200_TSCLK`; GPIO naming uses literal property strings in `devm_gpiod_get()`, so board descriptions must match; no buffered capture or events.

## `sources/bpf-next/drivers/iio/resolver/ad2s1210.c`
- Purpose: feature-rich SPI/regmap IIO driver for AD2S1210, covering angle/velocity reads, buffered capture, many fault-to-event mappings, configuration registers, labels, and debugfs register access.
- Important symbols/config: extensive register definitions and IIO ABI mapping comment; `ad2s1210_state` carries GPIOs, custom regmap hooks, clock rate, resolution, previous fault state, sample and scan buffers; `ad2s1210_push_events()` translates fault bits into IIO events.
- Dependencies/integration: depends on SPI, optional mode/resolution/reset GPIOs, external clock, regmap with custom `reg_read`/`reg_write`, and triggered buffer support; device properties drive fixed mode, resolution, and GPIO expectations.
- Risks/study notes: many semantics hinge on firmware properties (`adi,fixed-mode`, `assigned-resolution-bits`, GPIO arrays); regmap reads of the fault register clear latched faults, so ordering matters; buffer path and direct path both manually toggle the SAMPLE line and may switch device mode around each transaction; label mapping for sine/cosine channels appears inverted relative to channel numbers in comments, worth checking if user-visible naming matters.

## `sources/bpf-next/drivers/iio/resolver/ad2s90.c`
- Purpose: minimal SPI IIO driver for AD2S90 angle-only resolver converter.
- Important symbols/config: enforces `AD2S90_MAX_SPI_FREQ_HZ` because of chip timing between CS and SCLK; raw read packs 12-bit angle from two bytes; scale is exported as `2*pi / 2^12` via `IIO_VAL_FRACTIONAL_LOG2`.
- Dependencies/integration: SPI-only, direct mode only, single `IIO_ANGL` channel.
- Risks/study notes: no explicit SPI mode setup here, so platform defaults matter; driver rejects over-fast SPI clock early in probe; no event/buffer support.

## `sources/bpf-next/drivers/iio/temperature/Kconfig`
- Purpose: Kconfig menu for temperature-related IIO drivers in this subset and beyond.
- Important symbols/config: entries in this manifest include `IQS620AT_TEMP`, `LTC2983`, `MAXIM_THERMOCOUPLE`, `HID_SENSOR_TEMP`, `MAX30208`, `MAX31856`, `MAX31865`, and `MCP9600`.
- Dependencies/integration: mixes I2C, SPI, and HID sensor-hub dependencies; some symbols select helper frameworks like `REGMAP_SPI`, `IIO_BUFFER`, and `IIO_TRIGGERED_BUFFER`.
- Risks/study notes: module names are documented in help text; dependency/select lines are useful for tracing expected subsystem integration before reading driver code.

## `sources/bpf-next/drivers/iio/temperature/Makefile`
- Purpose: build glue for temperature IIO drivers.
- Important symbols/config: object mappings for each `CONFIG_*` symbol; notable lines include `obj-$(CONFIG_MLX90632) += mlx90632.o` and `obj-$(CONFIG_MLX90632) += mlx90635.o`.
- Dependencies/integration: directly ties Kconfig selections to driver objects.
- Risks/study notes: `mlx90635.o` is gated by `CONFIG_MLX90632` rather than `CONFIG_MLX90635`, which is likely intentional or a visible configuration coupling, but worth verifying elsewhere because it is surprising from this file alone.

## `sources/bpf-next/drivers/iio/temperature/hid-sensor-temperature.c`
- Purpose: HID sensor-hub backed IIO temperature driver that converts HID report descriptors into an IIO temperature channel with buffered capture and trigger support.
- Important symbols/config: `temperature_state` stores HID common attributes, parsed report metadata, scaling, offset, and a scan buffer; `temperature_adjust_channel_bit_mask()` adapts IIO scan type to report size.
- Dependencies/integration: tightly coupled to HID sensor-hub helpers and the shared HID IIO trigger infrastructure in `../common/hid-sensors/hid-sensor-trigger.h`; uses platform device IDs of the form `HID-SENSOR-200033`.
- Risks/study notes: raw reads temporarily power the sensor on/off around synchronous fetches; capture path blindly casts sample payload to `s32`, so descriptor-derived size correctness matters; the driver relies on HID helper routines for sampling frequency and hysteresis semantics.

## `sources/bpf-next/drivers/iio/temperature/iqs620at-temp.c`
- Purpose: small platform IIO front-end exposing the Azoteq IQS620AT temperature register through the parent IQS62x MFD/regmap.
- Important symbols/config: reads `IQS620_TEMP_UI_OUT`; constant scale is `1000`; offset depends on parent hardware generation (`IQS620_HW_NUM_V3` threshold changes offset from `-100` to `-40`).
- Dependencies/integration: depends on the parent `iqs62x_core` object and regmap supplied by the MFD; direct-mode only with one temperature channel.
- Risks/study notes: all hardware-specific knowledge is delegated to the parent core; the unit interpretation depends on fixed scale/offset constants, so any datasheet change would surface here quickly.

## `sources/bpf-next/drivers/iio/temperature/ltc2983.c`
- Purpose: large SPI/regmap driver for LTC2983/2984/2986/LTM2985 multi-sensor temperature measurement ICs, including child-node-described channel assignment, custom sensor tables, EEPROM persistence, and per-channel IIO exposure.
- Important symbols/config: very large register/bitfield model; `ltc2983_sensor` plus type-specific subclasses (`thermocouple`, `rtd`, `thermistor`, `diode`, `rsense`, `adc`, `temp`) provide polymorphic `assign_chan` and `fault_handler` hooks; `ltc2983_parse_fw()` builds sensors from firmware children; `ltc2983_setup()` writes global config, channel assignment, and optionally populates IIO channel specs.
- Dependencies/integration: uses SPI regmap with 24-bit register framing, IRQ completion for conversion and EEPROM commands, regulator/reset GPIO, PM sleep ops, and extensive fwnode parsing of custom properties/references.
- Risks/study notes: this driver is highly firmware-description dependent, especially for child node topology, custom tables, and referenced channels; custom table packing is subtle and optimized around 24-byte Steinhart entries versus 6-byte generic entries; conversion wait time is fixed at 300 ms based on comments, not computed from actual channel config; resume path replays setup rather than relying on retained state.

## `sources/bpf-next/drivers/iio/temperature/max30208.c`
- Purpose: simple I2C temperature driver for MAX30208 using FIFO-based reads after on-demand conversion.
- Important symbols/config: `max30208_request()` triggers conversion and polls `MAX30208_STATUS_TEMP_RDY`; `max30208_update_temp()` drains FIFO entries, using overflow count to decide whether only the newest sample matters.
- Dependencies/integration: direct-mode IIO only; depends on SMBus byte/word helpers and a mutex to serialize conversion/read sequences.
- Risks/study notes: scale reports `5` as an integer with no denominator, so consumers must know the raw unit mapping from the chip spec; interrupt registers are defined but unused; overflow handling collapses to one read when overflow has occurred, which favors freshness over completeness.

## `sources/bpf-next/drivers/iio/temperature/max31856.c`
- Purpose: SPI thermocouple driver for MAX31856 exposing thermocouple temperature, ambient cold-junction temperature, oversampling ratio, type selection, and a few custom sysfs fault/filter controls.
- Important symbols/config: `max31856_init()` programs CR0/CR1 based on thermocouple type, averaging, open-circuit detection, and 50/60 Hz notch selection; raw reads decode separate thermocouple and cold-junction formats from multi-byte register windows.
- Dependencies/integration: SPI plus optional firmware property `thermocouple-type`; IIO custom attributes add `fault_ovuv`, `fault_oc`, and filter frequency control.
- Risks/study notes: configuration updates call `max31856_init()` but ignore its return value in some write paths (`write_raw`, filter setter), so users may get success even if reprogramming failed; thermocouple type defaults to K if property is absent; no buffered capture despite scale/oversampling configurability.

## `sources/bpf-next/drivers/iio/temperature/max31865.c`
- Purpose: SPI RTD-to-digital converter driver for MAX31865, exposing direct raw temperature codes, fixed scale, and simple filter/fault sysfs attributes.
- Important symbols/config: conversion sequence explicitly enables bias, waits, sets one-shot + clear-fault, waits according to 50/60 Hz mode, reads RTD MSB/LSB, then disables bias; optional `maxim,3-wire` property sets topology.
- Dependencies/integration: SPI-only direct-mode driver with a mutex; custom attributes expose over/under-voltage fault and notch frequency setting.
- Risks/study notes: read path is blocking and relatively slow because it sleeps around each measurement; filter changes are re-applied under lock; the driver exposes sampling-frequency-available text even though sampling is only via synchronous one-shot reads.

## `sources/bpf-next/drivers/iio/temperature/maxim_thermocouple.c`
- Purpose: combined SPI driver for MAX6675 and MAX31855-family thermocouple converters, with direct reads and triggered buffer support.
- Important symbols/config: chip table `maxim_thermocouple_chips[]` selects channel layout, read size, scan masks, and status bit checks; `maxim_thermocouple_read()` sign-extends fields using per-channel `scan_type.shift`; `tc_type` is derived from SPI device ID.
- Dependencies/integration: uses SPI plus IIO triggered buffer setup; MAX31855 variants share the same implementation but advertise different thermocouple types.
- Risks/study notes: the generic `max31855` device ID is explicitly deprecated and warns at probe; trigger handler pushes raw SPI frames directly into the buffer layout, so channel `scan_type` endianness is ABI-relevant; there is no locking around direct and buffered reads beyond `iio_device_claim_direct()` for raw paths.

## `sources/bpf-next/drivers/iio/temperature/mcp9600.c`
- Purpose: I2C driver for MCP9600/MCP9601 thermocouple EMF converters with hot/cold junction temperature channels and alert-backed threshold events.
- Important symbols/config: `mcp9600_type_map[]` converts DT thermocouple type enums to chip register encoding; `mcp9600_channels` is a 16-entry precomputed matrix selecting which event specs are attached depending on which named alert IRQs exist; alert limit/hysteresis registers are exposed through IIO event value/config callbacks.
- Dependencies/integration: uses SMBus reads/writes, `thermocouple-type` firmware property, optional named IRQs (`alert1`..`alert4`), and IIO threshold events with modifier-aware event codes for ambient versus hot junction.
- Risks/study notes: channel array selection is derived entirely from discovered IRQ names, so event ABI depends on platform wiring; alert polarity is inferred from IRQ trigger type; threshold write path clamps temperatures to chip-supported ranges before packing the fixed-point alert format.
