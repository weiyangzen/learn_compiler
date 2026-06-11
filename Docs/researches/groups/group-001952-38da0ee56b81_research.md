## `sources/bpf-next/drivers/iio/inkern.c`
- Purpose: core consumer-side IIO channel lookup and access layer. It maintains a global `iio_map_list` for legacy machine mappings, resolves firmware `io-channels`/`io-channel-names`, and exports the common `iio_channel_get*()`, `iio_read_channel_*()`, `iio_write_channel_*()`, and `iio_convert_raw_to_processed()` APIs.
- Important symbols/config: `struct iio_map_internal`, `iio_map_array_register()/unregister()`, `fwnode_iio_channel_get_by_name()`, `iio_channel_get_all()`, `iio_multiply_value()`, and the `info_exist_lock`-guarded read/write helpers. Firmware lookup falls back to system map lookup only on specific errors (`-ENODEV`, some `-EINVAL`/`-ENOENT` cases).
- Dependencies/integration/risk notes: depends on IIO core internals, fwnode/device core, and producer drivers exposing `iio_info`. Lifetime is reference-counted with `iio_device_get()/put()` and many helpers have `devm_` wrappers. Risks are mostly semantic: global linear map lookup, subtle error-code control flow, intentional truncation of fractional offsets during raw-to-processed conversion, limited `read_avail` max/min support for non-`IIO_VAL_INT`, and page-aligned buffer requirements for `ext_info`/label reads.

## `sources/bpf-next/drivers/iio/light/Kconfig`
- Purpose: build-time menu for IIO light/proximity/color/UV sensor drivers; entries are explicitly kept in alphabetical order.
- Important configuration: each `config` gates one driver/module name and encodes bus/subsystem dependencies (`I2C`, `ACPI`, `HID_SENSOR_HUB`, `MFD_*`, `(I2C || SPI)`), plus helper selections such as `REGMAP_I2C`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, `IIO_GTS_HELPER`, and split transport symbols like `ST_UVIS25_{I2C,SPI}`.
- Integration/study notes: this file is the top-level feature matrix for the light-sensor subtree and explains why some drivers expose buffered/event features while others are direct-mode only. Good places to study capability differences are the `select` lines and the few compound drivers (`APDS9960`, `AS73211`, `ST_UVIS25`, ChromeOS EC, HID).

## `sources/bpf-next/drivers/iio/light/Makefile`
- Purpose: maps `CONFIG_*` symbols from `Kconfig` to the concrete object files built in `drivers/iio/light/`.
- Important symbols/config: one `obj-$(CONFIG_...) += ...` per driver; `ST_UVIS25` is split into `st_uvis25_core.o` plus transport objects, and naming usually follows the module names documented in `Kconfig`.
- Integration/risk notes: this is the link-time view of the light-sensor subtree. The alphabetical ordering comment matters for maintainability; mismatches between `Kconfig` symbols and object names would surface here first.

## `sources/bpf-next/drivers/iio/light/acpi-als.c`
- Purpose: ACPI0008 ambient light sensor driver exposing one `IIO_LIGHT` channel plus timestamp, with both direct reads and triggered-buffer capture via ACPI notifications.
- Important symbols/config: `_ALI` is the only ACPI method actually read; `acpi_als_channels[]`, `acpi_als_read_raw()`, `acpi_als_notify()`, and `acpi_als_trigger_handler()` define the ABI. Probe allocates an IIO trigger, makes it the device trigger by default, sets up a triggered buffer, and installs an ACPI notify handler.
- Dependencies/integration/risk notes: depends on ACPI platform enumeration and IIO triggered-buffer infrastructure. Integration is straightforward: notification `0x80` causes `iio_trigger_poll_nested()` when the buffer is enabled and the device uses its own trigger. Risk/study point: the driver advertises only illuminance despite comments noting ACPI can expose more properties; `RAW` and `PROCESSED` are identical for ABI compatibility.

## `sources/bpf-next/drivers/iio/light/adjd_s311.c`
- Purpose: SMBus/I2C driver for the ADJD-S311 color sensor, exposing four 10-bit intensity channels (`RED/GREEN/BLUE/CLEAR`) with optional triggered-buffer capture.
- Important symbols/config: register macros for gain/integration/data, `adjd_s311_req_data()` measurement kick/poll loop, `ADJD_S311_CHANNEL()` channel macro, `read_raw`/`write_raw` handlers for raw, hardware gain, and integration time, and `adjd_s311_trigger_handler()` for buffered scans.
- Dependencies/integration/risk notes: depends on I2C SMBus helpers and IIO triggered-buffer setup. Integration is direct-mode plus buffer; there is no separate IRQ/event path. Risks visible in the code are the lack of any explicit serialization between direct reads and buffer reads, the hardcoded “4095 LSB ≈ 4 ms” integration-time interpretation from measurement rather than datasheet text, and the stated lack of calibration/offset/sleep support.

## `sources/bpf-next/drivers/iio/light/adux1020.c`
- Purpose: regmap-based I2C driver for the ADUX1020 photometric sensor, currently exposing proximity measurements, LED current control, and threshold events.
- Important symbols/config: large register/mask table, `adux1020_def_conf[]` default programming sequence, `adux1020_modes[]` (only `ADUX1020_MODE_PROX_I` is defined), FIFO helpers, `read_raw`/`write_raw`, and event config/value handlers for proximity thresholds.
- Dependencies/integration/risk notes: depends on `REGMAP_I2C`, IRQ support for events, and IIO direct/event interfaces. Integration role is “direct prox sensor with optional threshold IRQs”; the file even states `TODO: Triggered buffer support`. Main study/risk points are the opaque hardcoded register init table, mode switching plus interrupt-mask rewrites during measurements, and the fact that only one operating mode is wired up despite the broader chip capability enums.

## `sources/bpf-next/drivers/iio/light/al3000a.c`
- Purpose: very small regmap/regulator-backed ambient light driver that reports processed lux from a lookup table.
- Important symbols/config: `lux_table[]` converts the 6-bit sensor code to lux, `AL3000A_REG_SYSTEM/DATA`, `al3000a_set_pwr_on/off()`, and `al3000a_read_raw()` exposing only `IIO_CHAN_INFO_PROCESSED`.
- Dependencies/integration/risk notes: depends on I2C regmap, a `vdd` regulator, and simple PM sleep ops. Integration is minimal: no IRQs, no buffering, no raw/scale split. Risk/study point is that user-visible lux is quantized entirely by the static table; the driver intentionally hides the raw code.

## `sources/bpf-next/drivers/iio/light/al3010.c`
- Purpose: simple ambient light driver exposing raw ADC and selectable scale/gain range.
- Important symbols/config: `AL3010_GAIN_MASK`, `al3010_scales[][]`, `IIO_CONST_ATTR(in_illuminance_scale_available, ...)`, power-on/off helpers, and `read_raw`/`write_raw` for `RAW` and `SCALE`.
- Dependencies/integration/risk notes: depends on I2C regmap and PM sleep ops; integration is direct-mode only with no IRQ/threshold support. Visible study/risk point: comments say the ADC value spans two adjacent registers, but the implementation uses a single `regmap_read()` with an 8-bit regmap, so the register-access behavior should be verified carefully to avoid truncating raw data.

## `sources/bpf-next/drivers/iio/light/al3320a.c`
- Purpose: ambient light driver similar in shape to `al3010`, but with more chip setup registers and configurable averaging/wait defaults.
- Important symbols/config: `AL3320A_REG_CONFIG_RANGE/MEAN_TIME/WAIT`, `al3320a_scales[][]`, default mean/wait settings, `read_raw`/`write_raw`, and OF + ACPI match tables.
- Dependencies/integration/risk notes: depends on I2C regmap and PM sleep ops. Integration is direct-mode only; threshold/interrupt registers are defined but unused here. As with `al3010`, comments describe a multi-byte ADC result while `read_raw()` performs one `regmap_read()` against an 8-bit regmap, so this read path is the first thing to verify when studying correctness.

## `sources/bpf-next/drivers/iio/light/apds9160.c`
- Purpose: combined ALS/proximity driver with regmap-field configuration, runtime channel state cached in software, optional IRQ-backed threshold events, and device-property-based proximity cancellation tuning.
- Important symbols/config: paired channel arrays with and without events, large rate/gain/current/scale maps, `struct apds9160_chip`, `apds9160_set_*()` helpers, `read_avail`, `write_raw_get_fmt`, threshold read/write helpers, and `apds9160_ps_init_analog_cancellation()` parsing `ps-cancellation-*` properties.
- Dependencies/integration/risk notes: depends on `REGMAP_I2C`, optional `vdd` regulator enable, optional IRQ, and IIO event support. Integration role is a modern direct-mode driver whose exported values often come from cached state rather than rereading hardware registers. Visible risks/study points: unknown part IDs only log instead of failing, available ALS scales depend on cached integration time, and event capability is compiled into the channel table only when an IRQ exists.

## `sources/bpf-next/drivers/iio/light/apds9300.c`
- Purpose: older SMBus ambient-light driver that computes lux from two ADC channels and optionally exposes threshold interrupts.
- Important symbols/config: command/register bits, `apds9300_calculate_lux()`, cached software state in `struct apds9300_data` (`power_state`, thresholds, interrupt enable), separate `iio_info` tables with and without IRQ support, and explicit suspend/resume power control.
- Dependencies/integration/risk notes: depends on SMBus byte/word accesses and optional IRQ. Integration is manual rather than `devm_iio_device_register()`: probe/remove call `iio_device_register()/unregister()` directly. Risks/study points: threshold values are cached in RAM and not initialized from device reads, operations return `-EBUSY` when suspended/powered off, and the interrupt path reports threshold events on the raw intensity channel rather than the processed lux channel.

## `sources/bpf-next/drivers/iio/light/apds9306.c`
- Purpose: newer ambient-light driver using regmap fields, runtime PM, and the IIO Gain-Time-Scale helper namespace to expose raw ALS/clear data, scale, integration time, sampling rate, and rich threshold/adaptive-threshold events.
- Important symbols/config: `apds9306_gts_mul[]`, gain/time tables, dual channel sets with/without events, event attribute group, regfield initialization, `apds9306_read_data()` polling logic, and `apds9306_*_{get,set}` helpers for time/frequency/scale/event parameters.
- Dependencies/integration/risk notes: depends on `REGMAP_I2C`, `IIO_GTS_HELPER`, regulator enable, optional IRQ, and runtime PM. Integration role is a feature-rich ALS driver with shared logic for both interrupt-driven events and on-demand reads. Visible risks: `apds9306_read_data()` calls `pm_runtime_resume_and_get()` but several error exits do not `pm_runtime_put_autosuspend()`, and `apds9306_irq_handler()` returns a raw negative error from a function typed `irqreturn_t` if `regmap_field_read()` fails.

## `sources/bpf-next/drivers/iio/light/apds9960.c`
- Purpose: multi-function APDS9960 driver combining proximity, gesture FIFO capture, ALS/clear/RGB intensity reads, calibration-bias controls, threshold events, kfifo-buffered gesture scans, and runtime PM.
- Important symbols/config: large register map plus regmap access tables, `apds9960_channels[]` spanning proximity/gesture/color data, gain/integration-time maps, calibration-offset register map, event handlers, `apds9960_read_gesture_fifo()`, and buffer setup ops that enable/disable the gesture engine around kfifo use.
- Dependencies/integration/risk notes: depends on `REGMAP_I2C`, IIO kfifo buffer support, mandatory IRQ handling, and runtime PM. Integration is broader than most files here: direct reads, events, and buffered gesture streaming live in one driver. Visible risk/study points: the gesture FIFO loop uses `cnt = apds9660_fifo_is_empty(data) > 0`, which assigns a boolean instead of the FIFO level, so gesture draining logic is suspicious; `read_raw()` hard-fails with `-EBUSY` while gesture mode is running; and event toggles return `-EINVAL` when asked to set the current state again.

## `sources/bpf-next/drivers/iio/light/as73211.c`
- Purpose: shared driver for AMS AS73211 color and AS7331 UV variants, exposing raw/scaled channels, programmable sample frequency/gain/integration time, optional ready IRQ, and triggered-buffer capture.
- Important symbols/config: device-specific `struct as73211_spec_dev_data`, separate channel tables for XYZ vs UVA/UVB/DUV, cached config registers (`osr/creg1/2/3`), integration-time math helpers, `as73211_req_data()` measurement sequencing with bus locking, and buffer logic that optimizes full-scan vs color-only transfers.
- Dependencies/integration/risk notes: depends on I2C SMBus plus raw I2C transfer helpers, optional IRQ, triggered-buffer support, and PM sleep ops. Integration role is notable because direct reads and buffered capture both trigger real conversions rather than sampling a continuously running ADC. Risks/study notes: measurements intentionally hold the I2C bus segment locked for the conversion window, buffered overflow handling saturates color/UV channels to `U16_MAX`, and variant behavior is selected strictly from match data plus the post-reset `AGEN` identity check.
