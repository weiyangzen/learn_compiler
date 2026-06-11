## `sources/bpf-next/drivers/iio/light/isl76682.c`
- Purpose: I2C IIO driver for ISL76682 ambient-light and IR intensity readings, exposing `IIO_LIGHT` and `IIO_INTENSITY` with raw, scale, and shared integration-time metadata.
- Important symbols/config: `isl76682_chip` caches `range` and last `command`; `isl76682_range_table[]` maps register range codes to ALS/IR micro-scale values; `isl76682_get()` rewrites `ISL76682_REG_COMMAND` only when mode/range changes, then waits `ISL76682_CONV_TIME_MS`.
- Dependencies/integration: built on `regmap`, `devm_iio_device_alloc()`, and standard I2C/OF tables; probe clears the command/config register, installs a devm cleanup action, and registers a direct-mode IIO device.
- Risks/study notes: raw reads use `regmap_bulk_read(..., data, 2)` into an `int *` rather than an explicit `__le16`, which is endian/layout-sensitive; scale writes only update cached `chip->range`, so hardware programming is deferred until next read; the cleanup path intentionally assumes command register state even after write failure.

## `sources/bpf-next/drivers/iio/light/jsa1212.c`
- Purpose: ambient-light plus proximity driver for JSA1212, exposing one `IIO_LIGHT` channel with raw/scale and one `IIO_PROXIMITY` raw channel.
- Important symbols/config: `jsa1212_als_enable()` / `jsa1212_pxs_enable()` gate the two sensor blocks; `jsa1212_als_range_val[]` backs ALS scale reporting; `jsa1212_chip_init()` programs default proximity sleep/current and interrupt persistence.
- Dependencies/integration: uses `regmap` with volatile marking for live data/interrupt registers, manual `iio_device_register()`/`unregister()`, ACPI and I2C match tables, plus simple PM suspend/resume hooks.
- Risks/study notes: `jsa1212_read_als_data()` reads 16 bits but does not mask to `JSA1212_ALS_DATA_MASK`, despite the sensor being documented as 12-bit; reads are one-shot style with fixed `msleep()` delays and no data-ready polling; TODOs in the header match visible gaps such as no interrupt/range userspace support.

## `sources/bpf-next/drivers/iio/light/lm3533-als.c`
- Purpose: platform/MFD child driver for the LM3533 ambient-light block, exposing ADC readings, zone-based output-current tables, and threshold/hysteresis event controls.
- Important symbols/config: `lm3533_als_get_zone()` uses cached `atomic_t zone` when interrupts are enabled; `lm3533_als_get_target_reg()` and `lm3533_als_get_threshold_reg()` compute the device’s mapper/threshold register layout; many custom sysfs attributes are synthesized through `struct lm3533_als_attribute`.
- Dependencies/integration: depends on parent MFD helpers from `<linux/mfd/lm3533.h>` (`lm3533_read/write/update`), requires platform data (`struct lm3533_als_platform_data`), optionally installs a threaded IRQ, and registers an IIO direct-mode device with attribute groups.
- Risks/study notes: threshold writes are serialized with `thresh_mutex` and explicitly reject “negative hysteresis”; interrupt-enabled zone reads rely on cached state rather than rereading hardware; integration is tightly coupled to parent platform data and MFD plumbing, so this file is not standalone.

## `sources/bpf-next/drivers/iio/light/ltr390.c`
- Purpose: combined Lite-On LTR390 ALS/UV IIO driver with raw reads, configurable gain/integration/sampling rate, threshold events, debugfs register access, and runtime PM.
- Important symbols/config: `ltr390_data` tracks current mode, gain, integration time, and whether IRQ-based PM hold is active; `ltr390_counts_per_uvi()` derives UV scale from current gain/time; `ltr390_event_spec[]` wires rising/falling/either threshold events for both `IIO_UVINDEX` and `IIO_LIGHT`.
- Dependencies/integration: uses `regmap` access tables, `pm_runtime_resume_and_get()` around reads/events, optional threaded IRQ for threshold pushes, and system/runtime PM ops to toggle `LTR390_SENSOR_ENABLE`.
- Risks/study notes: `ltr390_read_intr_prst()` multiplies the raw `LTR390_INT_PST` register value by sample period instead of extracting `LTR390_INT_PST_MASK`, so persistence reporting looks suspect; threshold bulk writes use `int val` memory directly for 3-byte registers, which is endian-sensitive; IRQ handler returns `ret` on read failure even though `irqreturn_t` should be an IRQ status code.

## `sources/bpf-next/drivers/iio/light/ltr501.c`
- Purpose: multi-variant Lite-On ALS/proximity driver covering `ltr501`, `ltr559`, `ltr301`, and `ltr303`, with lux processing, raw ALS/IR/PS channels, threshold events, and triggered-buffer capture.
- Important symbols/config: `ltr501_chip_info` selects per-variant gain tables, channel sets, active ALS mode bits, and IIO info structs; `ltr501_calculate_lux()` implements the visible/IR ratio conversion; `regmap_field` handles integration time, sampling rates, interrupt enables, and persistence.
- Dependencies/integration: relies on regulators `vdd`/`vddio`, ACPI/OF/I2C identification, `iio_triggered_buffer_setup()`, optional threaded IRQ for event delivery, and separate ALS/PS mutexes to avoid cross-channel register races.
- Risks/study notes: threshold and PS/ALS data bulk reads/writes use native integers for little-endian device registers in several places, so byte-order assumptions matter; sampling-frequency writes attempt rollback if persistence recomputation fails, which is a key state-coupling detail; variant selection is driven by match data plus chip `PART_ID`, not by one universal register map alone.

## `sources/bpf-next/drivers/iio/light/ltrf216a.c`
- Purpose: ALS-only driver for LTRF216A and compatible LTR308 parts, exposing raw counts, processed lux, writable integration time, and runtime-PM-backed one-shot reads.
- Important symbols/config: `ltr_chip_info` differentiates chips with/without clear-data registers and per-chip lux multipliers; `ltrf216a_read_data()` polls `LTRF216A_MAIN_STATUS` for `LTRF216A_ALS_DATA_STATUS` then reads 24-bit data; processed lux is reported as a fractional value over `als_gain_fac * int_time_fac`.
- Dependencies/integration: built on `regmap` with custom readable/writable/volatile callbacks, runtime PM with regcache save/restore, and match-data-provided chip info from OF/I2C IDs.
- Risks/study notes: `ltrf216a_get_lux()` takes a runtime-PM reference and returns early on read failure without a matching `pm_runtime_put_autosuspend()`, so failed processed reads can leak a PM usage count; gain is hardcoded (`als_gain_fac = 3`) even though an `ALS_GAIN` register exists; regmap locking is disabled and external mutexing is expected.

## `sources/bpf-next/drivers/iio/light/lv0104cs.c`
- Purpose: minimal direct-I2C ambient-light driver for LV0104CS, exposing processed lux plus tunable calibration scale, measurement scale, and integration time.
- Important symbols/config: `lv0104cs_mapping` tables encode device command bits and userspace-visible values; `lv0104cs_get_lux()` composes a measurement command, waits per integration-time bucket, reads a big-endian ADC value, then converts it according to gain setting.
- Dependencies/integration: no `regmap`; uses `i2c_master_send()`/`recv()` directly, simple mutex protection, sysfs “*_available” attributes, and devm IIO registration.
- Risks/study notes: if measurement or ADC read fails after sending the measure command, the sensor may not be returned to sleep because the sleep write is skipped; calibration scale is applied by programming sensor sensitivity rather than by host-side math; scale/int-time setters only update cached indices and rely on `get_lux()` to push settings on next measurement.

## `sources/bpf-next/drivers/iio/light/max44000.c`
- Purpose: MAX44000 ambient/proximity driver with raw ALS/proximity reads, writable LED current output control, and triggered-buffer support for ALS+proximity capture.
- Important symbols/config: ALS scale is exposed through `ALSPGA`, integration time through `ALSTIM`, and raw ALS reads internally compensate for `ALSTIM` lost-resolution scaling; `max44000_write_led_current_raw()` handles the device’s non-linear TX current register encoding.
- Dependencies/integration: uses `regmap` with explicit readable/writable/volatile/precious filters, `devm_iio_triggered_buffer_setup()`, and plain I2C/ACPI matching.
- Risks/study notes: the driver intentionally ignores threshold/interrupt functionality and only clears initial status/config bits for sane polling/buffer operation; scale and integration-time writes use closest-match helpers rather than exact validation; ALS overflow is flattened to `0x3FFF` instead of surfacing a saturation/error state.

## `sources/bpf-next/drivers/iio/light/max44009.c`
- Purpose: ambient-light-only MAX44009 driver with processed lux reads, writable manual integration time, and rising/falling threshold events.
- Important symbols/config: `max44009_lux_raw()` decodes exponent/mantissa from split high/low lux registers; thresholds are encoded in a compressed exponent/mantissa byte via `max44009_threshold_byte_from_fraction()`; integration-time choices are fixed in `max44009_int_time_ns_array`.
- Dependencies/integration: uses SMBus helpers for config/event registers, a custom `i2c_transfer()` sequence for lux reads to avoid stop-bit-separated byte fetches, and optional threaded IRQ delivery for threshold events.
- Risks/study notes: `max44009_write_int_time()` uses `config &= int_time` instead of clearing `MAX44009_CFG_TIM_MASK` and ORing the chosen index, so it appears to corrupt unrelated config bits and may fail to program the intended timing; probe claims to clear stale interrupt state by reading `MAX44009_REG_CFG`, not `MAX44009_REG_INT_STATUS`; IRQ handler pushes an event for any nonzero return from `i2c_smbus_read_byte_data()`, which includes negative I/O errors.

## `sources/bpf-next/drivers/iio/light/noa1305.c`
- Purpose: simple ON Semiconductor NOA1305 ambient-light driver with raw counts, scale derived from integration time, and writable integration-time selection.
- Important symbols/config: `noa1305_scale_available[]` and `noa1305_int_time_available[]` are parallel tables keyed by the integration-time register encoding; probe validates a fixed `NOA1305_DEVICE_ID`, powers up, resets, and selects the default 800 ms integration time.
- Dependencies/integration: uses `regmap`, a `vin` regulator, OF/I2C matching, and a single `IIO_LIGHT` channel with `read_avail`.
- Risks/study notes: reads do not poll for conversion-ready or wait after changing integration time/reset, so returned data may depend on the device’s autonomous conversion behavior; only integration time is writable even though interrupt-related registers are declared writable in regmap; there is no explicit suspend/remove power-down path beyond regulator management.

## `sources/bpf-next/drivers/iio/light/opt3001.c`
- Purpose: Texas Instruments OPT3001/OPT3002 driver supporting single-shot reads, continuous threshold-event mode, optional IRQ-based end-of-conversion handling, and chip-specific scaling via `opt3001_chip_info`.
- Important symbols/config: `opt3001_get_processed()` is the core path, temporarily switching to single-shot mode and optionally hijacking the low-limit register for EOC interrupt signaling; thresholds are cached as exponent/mantissa pairs in `struct opt3001`; chip_info selects channel type (`IIO_LIGHT` vs `IIO_INTENSITY`) and conversion factors.
- Dependencies/integration: pure SMBus/I2C implementation with optional threaded IRQ, OF/I2C match-data wiring, and IIO event ops that switch the sensor between shutdown and continuous comparison mode.
- Risks/study notes: direct reads are blocked with `-EBUSY` while continuous event mode is active; the IRQ path relies on `ok_to_ignore_lock` to let interrupts access the device while a read holds the mutex, which is subtle synchronization; using the low-limit register for EOC means threshold state must be restored carefully after each IRQ-assisted single-shot read.

## `sources/bpf-next/drivers/iio/light/opt4001.c`
- Purpose: OPT4001 ambient-light driver exposing processed lux and configurable integration time, with packaging-specific lux coefficients selected from match data.
- Important symbols/config: `opt4001_read_lux_value()` reads two 16-bit big-endian result registers, validates the device’s 4-bit CRC via `opt4001_calculate_crc()`, reconstructs mantissa/exponent/counter, and scales by the package-specific `mul/div`; `opt4001_set_conf()` programs auto range, current integration time, and continuous mode.
- Dependencies/integration: uses `regmap` with 16-bit big-endian values, a `vdd` regulator, OF/I2C match-data for package choice, and a devm cleanup action intended to power the chip down.
- Risks/study notes: `opt4001_power_down()` reads `OPT4001_DEVICE_ID` and then writes the modified value into `OPT4001_CTRL`, which looks like the wrong source register for a control template; lux reads fail hard on CRC mismatch with no retry; the driver only exposes `IIO_LIGHT` processed output and not raw mantissa/exponent data.

## `sources/bpf-next/drivers/iio/light/opt4060.c`
- Purpose: full-featured OPT4060 RGBW color sensor driver with raw RGB/CLEAR channels, computed illuminance, threshold events, own-trigger data-ready mode, and triggered-buffer capture.
- Important symbols/config: `opt4060_set_driver_state()` coordinates one-shot vs continuous sampling and threshold-vs-data-ready IRQ modes; `opt4060_read_raw_value()` reconstructs 20-bit channel data with CRC validation; threshold encoding/decoding is done by `opt4060_calc_th_reg()` and `opt4060_calc_val_from_th_reg()`.
- Dependencies/integration: uses 16-bit big-endian `regmap`, `vdd` regulator, optional IRQ-backed trigger registration, `devm_iio_triggered_buffer_setup()`, and separate mutexes for IRQ mode switching vs event-enable bookkeeping.
- Risks/study notes: `opt4060_writable_reg()` returns `reg >= OPT4060_THRESHOLD_LOW || reg >= OPT4060_INT_CTRL`, which effectively marks almost every high register writable, including read-only `DEVICE_ID`; only one threshold-event source channel can be active at once, enforced in software; the trigger handler calls `opt4060_trigger_new_samples()` for the driver’s own trigger but ignores its return value.

## `sources/bpf-next/drivers/iio/light/pa12203001.c`
- Purpose: TXC PA12203001 combined proximity/ambient-light driver with runtime-PM-aware power gating and simple raw/scale IIO exposure.
- Important symbols/config: default register programming is centralized in `regvals[]`; `pa12203001_set_power_state()` coordinates ALS/PX enables with runtime PM and “needs_enable” flags; ALS scale is selected from `pa12203001_scales[]` via `PA12203001_AFSR_MASK`.
- Dependencies/integration: uses `regmap`, ACPI/I2C matching, runtime PM autosuspend, and manual `iio_device_register()`/`unregister()`.
- Risks/study notes: reads power sensors on and immediately fetch data with no explicit conversion wait, so freshness depends on device behavior after enable/resume; runtime-PM logic is asymmetric and fairly stateful because each engine may only be enabled during runtime-resume if the other was already active; there is no interrupt/event support despite several interrupt-related register defaults.
