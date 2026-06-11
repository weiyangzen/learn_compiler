## `sources/bpf-next/drivers/iio/pressure/hsc030pa_i2c.c`
- Purpose: I2C transport shim for Honeywell HSC/SSC pressure sensors; delegates all sensor logic to shared `hsc_common_probe()`.
- Key symbols: `hsc_i2c_recv()` sleeps `HSC_RESP_TIME_MS`, performs a single `i2c_transfer()` read of `HSC_REG_MEASUREMENT_RD_SIZE` into `data->buffer`; `hsc_i2c_probe()` gates on `I2C_FUNC_I2C`.
- Dependencies/integration: depends on `hsc030pa.h` for `struct hsc_data`, constants, and shared probe; binds via OF `"honeywell,hsc030pa"` and I2C ID `"hsc030pa"`.
- Risks/study notes: transport layer is intentionally thin; timing and parsing risks live in the unseen common core. Partial-transfer handling is correct (`ret != 1` -> `-EIO`).

## `sources/bpf-next/drivers/iio/pressure/hsc030pa_spi.c`
- Purpose: SPI transport shim for the same Honeywell HSC/SSC family.
- Key symbols: `hsc_spi_recv()` waits `HSC_RESP_TIME_MS` then calls `spi_read()` into the shared buffer; `hsc_spi_probe()` passes `hsc_spi_recv` into `hsc_common_probe()`.
- Dependencies/integration: same DT compatible and device name as the I2C variant; imports shared namespace `IIO_HONEYWELL_HSC030PA`.
- Risks/study notes: no SPI capability/config checks here, so bus mode assumptions must be satisfied by board setup or common code.

## `sources/bpf-next/drivers/iio/pressure/icp10100.c`
- Purpose: Full IIO driver for InvenSense ICP-10100 pressure/temperature sensors, including command protocol, OTP calibration loading, runtime PM, and pressure compensation math.
- Key symbols: `struct icp10100_state`, `struct icp10100_command`, `icp10100_send_cmd()` with CRC8 validation, `icp10100_read_cal_otp()`, `icp10100_get_measures()`, `icp10100_get_pressure()`, and IIO hooks for processed pressure, raw temperature, scale/offset, and oversampling.
- Dependencies/integration: uses plain I2C transfers, `crc8`, regulator `"vdd"`, runtime PM autosuspend, and IIO direct mode with two channels; OF match is `"invensense,icp10100"`.
- Risks/study notes: compensation uses large mixed-width integer math and cached OTP coefficients, so this file is the main place to study ABI units. Suspend/resume power-cycles the regulator and only soft-resets on resume; calibration is assumed persistent across power cycles.

## `sources/bpf-next/drivers/iio/pressure/mpl115.c`
- Purpose: Shared core for Freescale/NXP MPL115 pressure/temperature sensors across multiple buses.
- Key symbols: register constants, `struct mpl115_data`, `mpl115_request()` conversion trigger, `mpl115_comp_pressure()` fixed-point compensation using cached coefficients `a0/b1/b2/c12`, `mpl115_read_raw()`, and `mpl115_probe()`.
- Dependencies/integration: bus access is abstracted via `struct mpl115_ops` from `mpl115.h`; optional `"shutdown"` GPIO enables runtime-PM-backed low-power mode; exports `mpl115_probe` and PM ops namespace `IIO_MPL115`.
- Risks/study notes: `pm_runtime_get_sync()` error paths in `mpl115_read_raw()` return without a matching `pm_runtime_put_autosuspend()`, so failed reads can leak runtime PM usage counts.

## `sources/bpf-next/drivers/iio/pressure/mpl115.h`
- Purpose: Public header for the MPL115 shared core.
- Key symbols: `struct mpl115_ops` (`init/read/write` bus hooks), `mpl115_probe()`, and exported `mpl115_dev_pm_ops`.
- Dependencies/integration: includes `pm_runtime.h` because bus frontends wire the shared PM ops into their driver structs.
- Risks/study notes: the header is minimal; actual ABI and compensation behavior live entirely in `mpl115.c`.

## `sources/bpf-next/drivers/iio/pressure/mpl115_i2c.c`
- Purpose: I2C frontend for MPL115A2.
- Key symbols: `mpl115_i2c_read()` uses `i2c_smbus_read_word_swapped()`, `mpl115_i2c_write()` uses `i2c_smbus_write_byte_data()`, and `mpl115_i2c_probe()` requires `I2C_FUNC_SMBUS_WORD_DATA`.
- Dependencies/integration: passes `mpl115_i2c_ops` into shared `mpl115_probe()`; wires shared PM ops via `pm_ptr(&mpl115_dev_pm_ops)`.
- Risks/study notes: `id->name` is used as the IIO device name, so device-ID matching is the naming source for this transport.

## `sources/bpf-next/drivers/iio/pressure/mpl115_spi.c`
- Purpose: SPI frontend for MPL115A1.
- Key symbols: `struct mpl115_spi_buf` cached in `spi_set_drvdata()`, `mpl115_spi_read()` issuing a 4-byte transfer to fetch two adjacent bytes, and `mpl115_spi_write()` issuing a 2-byte command/value transfer.
- Dependencies/integration: reuses shared `mpl115_probe()` and PM ops; frontend-specific command encoding is `MPL115_SPI_READ/WRITE(address)`.
- Risks/study notes: SPI read path depends on a persistent per-device tx/rx buffer allocated during `init`; concurrency is expected to be serialized by the shared core lock.

## `sources/bpf-next/drivers/iio/pressure/mpl3115.c`
- Purpose: Complete I2C IIO driver for MPL3115A2 with direct reads, configurable sample frequency, threshold events, and triggered buffering.
- Key symbols: `mpl3115_request()` one-shot trigger via `CTRL_REG1.OST`, `mpl3115_samp_freq_table`, `mpl3115_fill_trig_buffer()`, `mpl3115_interrupt_handler()` for DRDY/PTH/TTH, `mpl3115_config_interrupt()`, and threshold read/write helpers.
- Dependencies/integration: uses SMBus block reads, IIO triggered buffers, IIO triggers/events, optional firmware IRQ names `"INT1"`/`"INT2"`, and sleep PM ops. Device identity is checked via `WHO_AM_I == 0xc4`.
- Risks/study notes: this file mixes direct mode and buffered mode carefully with `iio_device_claim_direct()`. Threshold/event semantics are pressure in 2 Pa units and temperature in signed 8-bit units, which matters for ABI review.

## `sources/bpf-next/drivers/iio/pressure/mprls0025pa.c`
- Purpose: Shared Honeywell MPR series core implementing pressure conversion, scaling/offset ABI, reset GPIO handling, optional EOC IRQ waiting, and triggered buffer support.
- Key symbols: transfer-function tables `mpr_func_spec`, variant/range tables, `mpr_read_pressure()` status-byte protocol and 24-bit count extraction, `mpr_read_raw()`, and `mpr_common_probe()` property parsing plus scale/offset computation.
- Dependencies/integration: relies on bus-specific `struct mpr_ops`, optional regulator `"vdd"`, optional `"reset"` GPIO, optional IRQ, and IIO triggered buffers; exports namespace `IIO_HONEYWELL_MPRLS0025PA`.
- Risks/study notes: driver supports two DT configuration styles: explicit `pmin/pmax` or symbolic `"honeywell,pressure-triplet"`. Busy status returns `-EBUSY` rather than polling, so userspace may need retries.

## `sources/bpf-next/drivers/iio/pressure/mprls0025pa.h`
- Purpose: Shared header for MPR core and bus frontends.
- Key symbols: protocol constants (`MPR_CMD_SYNC`, `MPR_CMD_NOP`, packet lengths), `enum mpr_func_id`, `struct mpr_data`, `struct mpr_ops`, and `mpr_common_probe()`.
- Dependencies/integration: `struct mpr_data` embeds both direct-mode raw buffers and buffered output layout (`pres` + aligned timestamp).
- Risks/study notes: `tx_buf` size equals measurement size, so write paths only use the first command byte plus whatever fixed packet length the frontend sends.

## `sources/bpf-next/drivers/iio/pressure/mprls0025pa_i2c.c`
- Purpose: I2C transport frontend for Honeywell MPR sensors.
- Key symbols: `mpr_i2c_read()` via `i2c_master_recv()`, `mpr_i2c_write()` via `i2c_master_send()` of `MPR_PKT_SYNC_LEN`, and probe-time `I2C_FUNC_SMBUS_READ_BYTE` capability check.
- Dependencies/integration: delegates to `mpr_common_probe()` with `client->irq`; OF compatible is `"honeywell,mprls0025pa"`.
- Risks/study notes: write path ignores its `cnt` argument and always sends a 3-byte sync packet, matching current core usage but making the ops contract narrower than its signature suggests.

## `sources/bpf-next/drivers/iio/pressure/mprls0025pa_spi.c`
- Purpose: SPI transport frontend for Honeywell MPR sensors.
- Key symbols: `mpr_spi_xfer()` uses two SPI transfers, the first being a dummy delay-only transfer to satisfy datasheet `tHDSS` timing before the first clock edge.
- Dependencies/integration: same shared core as I2C; read and write both map to the same SPI full-duplex helper.
- Risks/study notes: frontend relies on `spi_sync_transfer()` semantics for the no-data delay phase; this file is where SPI-specific timing compliance is encoded.

## `sources/bpf-next/drivers/iio/pressure/ms5611.h`
- Purpose: Public header for MS5611/MS5607 shared core plus bus frontends.
- Key symbols: protocol constants, sensor-type enum, `struct ms5611_osr`, and `struct ms5611_state` with function pointers for reset, PROM reads, ADC conversions, and compensation.
- Dependencies/integration: note in comments that `ms5611_osr.cmd` must stay word-aligned for SPI code.
- Risks/study notes: state is intentionally transport-agnostic; bus frontends must populate all function pointers before calling `ms5611_probe()`.

## `sources/bpf-next/drivers/iio/pressure/ms5611_core.c`
- Purpose: Shared core for MS5611/MS5607 sensors with PROM CRC validation, oversampling selection, compensation formulas, triggered buffering, and IIO registration.
- Key symbols: `ms5611_prom_is_valid()`, `ms5611_read_prom()`, `ms5611_temp_and_pressure_compensate()`, `ms5607_temp_and_pressure_compensate()`, `ms5611_read_raw()/write_raw()`, channel definitions, and `ms5611_probe()`.
- Dependencies/integration: needs bus-provided reset/PROM/ADC ops and optional regulator `"vdd"`; exports namespace `IIO_MS5611`.
- Risks/study notes: `ms5611_prom_is_valid()` mutates `prom[7]` by clearing the CRC nibble and does not restore it; harmless for current usage, but worth remembering if raw PROM contents ever matter later.

## `sources/bpf-next/drivers/iio/pressure/ms5611_i2c.c`
- Purpose: I2C frontend for MS5611/MS5607.
- Key symbols: SMBus implementations of reset, PROM word reads, 24-bit ADC reads, and sequential temp/pressure conversions using the selected OSRs.
- Dependencies/integration: requires write-byte, read-word, and I2C block SMBus capabilities; chooses core compensation type from `i2c_device_id.driver_data`.
- Risks/study notes: conversion sequence is temperature first, then pressure; effective latency is the sum of both selected OSR conversion times.

## `sources/bpf-next/drivers/iio/pressure/ms5611_spi.c`
- Purpose: SPI frontend for MS5611/MS5607.
- Key symbols: `spi_w8r16be()` for PROM, `spi_write_then_read()` for reset and ADC, and the alignment-sensitive use of `&osr->cmd`.
- Dependencies/integration: sets `SPI_MODE_0`, clamps speed to 20 MHz, and delegates the rest to the shared core.
- Risks/study notes: the word-alignment constraint from `ms5611.h` is directly relevant here; changing `struct ms5611_osr` layout would be dangerous.

## `sources/bpf-next/drivers/iio/pressure/ms5637.c`
- Purpose: I2C driver for several Measurement Specialties pressure/temperature parts using a shared `ms_sensors` helper layer.
- Key symbols: `struct ms_tp_data`, `ms5637_samp_freq[]`, `ms5637_read_raw()/write_raw()`, per-chip `ms_tp_hw_data`, and `ms5637_probe()`.
- Dependencies/integration: heavily depends on unseen `../common/ms_sensors/ms_sensors_i2c.h` helpers for reset, PROM parsing, and compensated reads; device selection comes from match data.
- Risks/study notes: file exposes only processed values and sampling-frequency selection; actual conversion algorithms and PROM integrity handling are external to this file.

## `sources/bpf-next/drivers/iio/pressure/rohm-bm1390.c`
- Purpose: Full regmap-based I2C driver for ROHM BM1390 with direct reads, FIFO-backed hardware buffering, optional DRDY trigger, and software-managed timestamps.
- Key symbols: regmap access tables, `bm1390_pressure_read()`, `bm1390_meas_set()`, FIFO machinery `__bm1390_fifo_flush()/bm1390_fifo_flush()`, trigger handlers, watermark handling, and `bm1390_chip_init()`.
- Dependencies/integration: uses regulator `"vdd"`, regmap, IIO triggered buffers, optional IRQ-backed trigger/FIFO mode, and OF compatible `"rohm,bm1390glv-z"`.
- Risks/study notes: `bm1390_read_data()` always returns `0` after attempting a read, even if the read failed, which can suppress direct-read errors. FIFO timestamp interpolation is a core behavior to study if buffered accuracy matters.

## `sources/bpf-next/drivers/iio/pressure/sdp500.c`
- Purpose: Minimal I2C IIO driver for Sensirion SDP500 differential pressure sensors.
- Key symbols: `sdp500_start_measurement()`, CRC8 setup/table, `sdp500_read_raw()` verifying a 2-byte sample plus CRC byte, and a fixed pressure scale of `1/60`.
- Dependencies/integration: uses a regulator `"vdd"` and SMBus write plus raw I2C receive; probe discards the first measurement after starting continuous conversions.
- Risks/study notes: raw values are exposed without sign extension or additional interpretation here; ABI assumptions come from the fixed fractional scale only.

## `sources/bpf-next/drivers/iio/pressure/st_pressure.h`
- Purpose: Shared declarations for STMicroelectronics pressure drivers.
- Key symbols: `enum st_press_type`, canonical device-name macros, `default_press_pdata`, and buffer/trigger declarations guarded by `CONFIG_IIO_BUFFER`.
- Dependencies/integration: built on top of the common `st_sensors` framework rather than standalone bus logic.
- Risks/study notes: `default_press_pdata` forces DRDY on INT1 when platform data is absent and the sensor supports DRDY.

## `sources/bpf-next/drivers/iio/pressure/st_pressure_buffer.c`
- Purpose: Shared triggered-buffer glue for ST pressure sensors.
- Key symbols: `st_press_trig_set_state()` delegates DRDY IRQ enable/disable, while postenable/predisable toggle sensor enable state through `st_sensors_set_enable()`.
- Dependencies/integration: buffer setup uses common `st_sensors_trigger_handler` and exports `st_press_allocate_ring()`.
- Risks/study notes: all interesting data formatting is delegated to the common ST sensors layer; this file is pure mode plumbing.

## `sources/bpf-next/drivers/iio/pressure/st_pressure_core.c`
- Purpose: Main shared core for multiple ST pressure families, defining channels, per-chip register/settings tables, ABI scale/offset rules, and common probe flow.
- Key symbols: extensive comments deriving pressure and temperature ABI math, channel arrays for legacy/newer parts, `st_press_sensors_settings[]`, `st_press_read_raw()/write_raw()`, `st_press_get_settings()`, and `st_press_common_probe()`.
- Dependencies/integration: tightly coupled to the unseen `st_sensors` framework for ID verification, ODR/fullscale programming, debugfs register access, triggers, and bus setup.
- Risks/study notes: the per-chip settings table is the critical map of WAI values, ODR masks, fullscale gains, DRDY wiring, and SPI multi-read behavior. Most transport-independent behavior is table-driven here.

## `sources/bpf-next/drivers/iio/pressure/st_pressure_i2c.c`
- Purpose: I2C frontend for the ST pressure family.
- Key symbols: OF/ACPI/I2C match tables, `st_press_i2c_probe()`, `st_sensors_dev_name_probe()`, `st_sensors_i2c_configure()`, and `st_sensors_power_enable()`.
- Dependencies/integration: resolves a sensor name into a `st_sensor_settings` entry, then hands off to shared `st_press_common_probe()`.
- Risks/study notes: naming is important because settings lookup is name-based; unsupported or mismatched names fail probe early.

## `sources/bpf-next/drivers/iio/pressure/st_pressure_spi.c`
- Purpose: SPI frontend for the same ST pressure family.
- Key symbols: DT compatibility table, `st_press_spi_probe()`, `st_sensors_spi_configure()`, and dual SPI ID naming to keep compatibility with old `*-press` modaliases.
- Dependencies/integration: same shared core as I2C; uses name lookup against `st_press_get_settings()`.
- Risks/study notes: modalias normalization through `st_sensors_dev_name_probe()` matters because the settings table is keyed by exact device names.

## `sources/bpf-next/drivers/iio/pressure/t5403.c`
- Purpose: I2C driver for EPCOS T5403 with selectable pressure conversion time and software compensation using ten calibration coefficients.
- Key symbols: `t5403_read()` command composition, `t5403_comp_pressure()`, `t5403_comp_temp()`, `t5403_pressure_conv_ms[]`, and integration-time read/write support.
- Dependencies/integration: uses SMBus word and block access; probe validates the mirrored slave address register and reads all calibration coefficients into `data->c`.
- Risks/study notes: compensation is entirely local fixed-point math; integration time only affects pressure conversions, not temperature conversions.

## `sources/bpf-next/drivers/iio/pressure/zpa2326.c`
- Purpose: Large shared core for Murata ZPA2326 supporting direct one-shot reads, externally triggered buffering, internally triggered continuous mode, FIFO handling, runtime PM, and regulator-controlled power sequencing.
- Key symbols: register access policy helpers, power helpers (`zpa2326_power_on/off`, `enable_device`, `sleep`, `reset_device`), one-shot flow (`config_oneshot`, `start_oneshot`, wait/poll completion, `sample_oneshot`), FIFO helpers (`clear_fifo`, `dequeue_pressure`, `fill_sample_buffer`), PM ops, IRQ handling, trigger ops, and `zpa2326_probe()/remove()`.
- Dependencies/integration: uses regmap, `vref` and `vdd` regulators, runtime PM autosuspend, IIO triggered buffers, optional internal hardware trigger, and bus-specific frontends supplying regmap plus expected hardware ID.
- Risks/study notes: this file is the main behavior hub. It mixes direct mode, external triggers, and self-triggered continuous mode, so the `waken`/PM/FIFO state transitions deserve careful study. One notable oddity is `zpa2326_preenable_buffer()` storing `priv->waken = iio_priv(indio_dev)`, effectively a pointer-to-bool truth assignment rather than the resume result.

## `sources/bpf-next/drivers/iio/pressure/zpa2326.h`
- Purpose: Shared header for ZPA2326 core and bus frontends.
- Key symbols: complete register map, device ID constants, exported regmap policy helpers, `zpa2326_probe()`, `zpa2326_remove()`, and conditional PM ops macro `ZPA2326_PM_OPS`.
- Dependencies/integration: bus frontends use these constants both for regmap setup and for probe/remove wiring.
- Risks/study notes: header encodes the entire visible register ABI for this family; the core file assumes these constants exactly.

## `sources/bpf-next/drivers/iio/pressure/zpa2326_i2c.c`
- Purpose: I2C frontend for ZPA2326 using regmap.
- Key symbols: `zpa2326_regmap_i2c_config` with bit-7 read flag, `zpa2326_i2c_hwid()` deriving expected hardware ID from the I2C address SA0 bit, and thin probe/remove wrappers.
- Dependencies/integration: delegates all runtime behavior to shared `zpa2326_probe()`/`remove()` and shared PM ops.
- Risks/study notes: address-dependent ID expectation is specific to I2C and is the main frontend nuance.

## `sources/bpf-next/drivers/iio/pressure/zpa2326_spi.c`
- Purpose: SPI frontend for ZPA2326 using regmap.
- Key symbols: `zpa2326_regmap_spi_config` with read and auto-increment flag bits, SPI mode enforcement to `SPI_MODE_3`, 1 MHz speed cap, and shared-core probe/remove calls.
- Dependencies/integration: unlike I2C, expected hardware ID is the fixed `ZPA2326_DEVICE_ID`.
- Risks/study notes: this frontend explicitly corrects DT misconfiguration by forcing mode and speed before probing the shared core.

## `sources/bpf-next/drivers/iio/proximity/Kconfig`
- Purpose: Build-time menu for IIO lightning/proximity/distance drivers in this subtree.
- Key symbols/configuration: per-driver `config` entries specify bus dependencies and `select` requirements such as `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, `REGMAP_I2C`, `RESET_CONTROLLER`, and shared `SX_COMMON`.
- Dependencies/integration: directly controls which modules in the matching `Makefile` are built; module names are documented in help text.
- Risks/study notes: the first menu is titled `"Lightning sensors"` but lives under `drivers/iio/proximity`; otherwise this is straightforward dependency metadata.

## `sources/bpf-next/drivers/iio/proximity/Makefile`
- Purpose: Object list for proximity/lightning IIO drivers.
- Key symbols/configuration: `obj-$(CONFIG_...) += ...` lines map Kconfig symbols to module objects, with a comment requiring alphabetical order.
- Dependencies/integration: includes standalone drivers and shared `sx_common.o`; file names match the module names described in Kconfig.
- Risks/study notes: no build logic beyond symbol-to-object mapping.

## `sources/bpf-next/drivers/iio/proximity/as3935.c`
- Purpose: SPI IIO driver for the AMS AS3935 lightning sensor, with raw distance reads, sysfs sensitivity tuning, noise indication, IRQ handling, and triggered buffering.
- Key symbols: register definitions, `struct as3935_state`, low-level `as3935_read()/write()`, sysfs attrs `sensor_sensitivity` and `noise_level_tripped`, delayed IRQ work `as3935_event_work()`, trigger handler, and suspend/resume recalibration.
- Dependencies/integration: requires an IRQ, uses a device property `"ams,tuning-capacitor-pf"` and optional `"ams,nflwdth"`, allocates its own IIO trigger, and uses triggered buffers.
- Risks/study notes: configuration writes in `as3935_sensor_sensitivity_store()` ignore the return value of `as3935_write()`. IRQ handling intentionally delays processing by 3 ms so the estimated-distance register can settle.

## `sources/bpf-next/drivers/iio/proximity/aw96103.c`
- Purpose: I2C regmap driver for Awinic AW96103/AW96105 capacitive proximity sensors with per-channel raw reads, threshold/debounce/hysteresis events, IRQ reporting, and firmware-loaded register configuration.
- Key symbols: huge default register table, channel/event definitions, firmware parsing helpers (`aw96103_parsing_bin_file`, `aw96103_cfg_all_loaded`), per-channel event read/write helpers, `aw96103_irq()`, and probe flow with reset, chip-init wait, async firmware request, and IRQ setup.
- Dependencies/integration: uses regulator `"vcc"`, regmap 16-bit/32-bit accesses, OF/I2C match data to distinguish AW96103 vs AW96105 channel counts, and firmware file `aw96103_0.bin`.
- Risks/study notes: configuration loading is asynchronous via `request_firmware_nowait()`, so the IIO device can be registered before firmware-derived setup completes. If firmware is missing, `aw96103_cfg_update()` just logs and returns rather than falling back to defaults, leaving a visible initialization gap.

## `sources/bpf-next/drivers/iio/proximity/cros_ec_mkbp_proximity.c`
- Purpose: Platform IIO driver exposing a ChromeOS EC proximity switch through the MKBP event protocol.
- Key symbols: `struct cros_ec_mkbp_proximity_data`, `cros_ec_mkbp_proximity_query()` using `EC_CMD_MKBP_INFO`, `cros_ec_mkbp_proximity_parse_state()`, notifier callback `cros_ec_mkbp_proximity_notify()`, event push logic, and simple read/event-config IIO hooks.
- Dependencies/integration: depends on a parent `cros_ec_device`, registers a blocking notifier on the EC event chain, and exposes one `IIO_PROXIMITY` channel with threshold events.
- Risks/study notes: event direction is encoded as `FALLING` when proximity becomes true and `RISING` when it becomes false, so consumers must interpret “near/far” through that mapping rather than assuming generic direction semantics.
