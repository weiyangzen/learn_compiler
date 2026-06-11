## `sources/bpf-next/drivers/iio/frequency/adrf6780.c`
Purpose: SPI IIO driver for the Analog Devices ADRF6780 RF upconverter/mixer, exposing ADC readback, linearization DAC, and I/Q phase trim controls.
Important symbols: register/bitfield map macros; `struct adrf6780_state` caches DT-configured enable bits and owns the shared 3-byte SPI buffer; `adrf6780_read_raw()`/`write_raw()` map IIO `RAW`, `SCALE`, and `PHASE`; `adrf6780_init()` resets, validates chip ID `0xA`, then programs enable/LO/ADC state.
Dependencies/integration: uses SPI, clk (`lo_in` must exist and be enabled), IIO direct mode, DT/firmware booleans (`adi,*` properties), and debugfs register access via `debugfs_reg_access`; bound by SPI ID and OF compatible `adi,adrf6780`.
Risks/study notes: raw register writes for `SCALE` and phase are minimally range-checked, so invalid userspace values rely on hardware masking; ADC flow assumes status becomes valid after a fixed 200-250 us delay; `adrf6780_powerdown()` only clears `ENABLE`, not other programmed state.

## `sources/bpf-next/drivers/iio/gyro/Kconfig`
Purpose: Kconfig menu for IIO digital gyroscope drivers.
Important configuration: one symbol per driver family, with transport/library dependencies and `select` chains for common helpers like `IIO_ADIS_LIB`, `REGMAP_*`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, and ST sensor core layers.
Integration role: drives which gyroscope objects/modules are built and whether split transport modules (`*_i2c`, `*_spi`) are compiled.
Risks/study notes: some dependencies use `SPI_MASTER`, others `SPI`; module names documented in help text are part of the user-visible build ABI; ordering comment indicates manual maintenance convention.

## `sources/bpf-next/drivers/iio/gyro/Makefile`
Purpose: build wiring for the gyroscope subtree.
Important symbols/configuration: maps `CONFIG_*` symbols to objects/modules; multi-object compositions include `mpu3050-objs` and conditional buffer objects for `itg3200` and `st_gyro`.
Integration role: reflects Kconfig split between core and transport modules (`bmg160_*`, `fxas21002c_*`, `st_gyro_*`), and ties buffer support to `CONFIG_IIO_BUFFER`.
Risks/study notes: `CONFIG_IIO_SSP_SENSORS_COMMONS` is referenced here but not shown in the local Kconfig subset; ST/MPU composition means symbol changes affect module naming/link layout.

## `sources/bpf-next/drivers/iio/gyro/adis16080.c`
Purpose: simple SPI IIO driver for ADIS16080/ADIS16100 yaw-rate gyroscopes with extra temp and analog input channels.
Important symbols: `adis16080_read_sample()` performs a two-transfer SPI transaction and sign-extends 12-bit samples; `adis16080_chip_info[]` differentiates scale constants between ADIS16080 and ADIS16100; four IIO channels expose Z angular velocity, two voltages, and temperature.
Dependencies/integration: direct SPI + IIO direct mode only, no trigger/buffer support; transport match is SPI ID table only.
Risks/study notes: scale/offset conversions are hardcoded from datasheet comments; no explicit device ID readback, so correctness depends on board identification via SPI modalias.

## `sources/bpf-next/drivers/iio/gyro/adis16130.c`
Purpose: SPI IIO driver for ADIS16130 high-precision angular rate sensor.
Important symbols: 24-bit register protocol implemented in `adis16130_spi_read()` using a 4-byte shared buffer; channels expose Z angular velocity and temperature with raw/scale/offset.
Dependencies/integration: standalone SPI direct-mode IIO driver, no triggered buffer; module alias `spi:adis16130` supports modalias binding.
Risks/study notes: no probe-time identity check or setup beyond allocation; raw values are returned unsigned from `get_unaligned_be24()`, while offsets handle signed interpretation in userspace math.

## `sources/bpf-next/drivers/iio/gyro/adis16136.c`
Purpose: richer SPI/IIO driver for ADIS16133/135/136/137 gyroscopes built on the shared ADIS IMU library.
Important symbols: `struct adis16136_chip_info` embeds per-part precision/fullscale and `adis_data`; sysfs adds writable `sampling_frequency`; `read_raw`/`write_raw` support raw, shared scale, gyro bias, and LPF 3dB frequency; optional debugfs exposes serial/product/flash count.
Dependencies/integration: requires `IIO_ADIS_LIB` and optional buffer/trigger helpers via `devm_adis_setup_buffer_and_trigger`; exports namespace dependency `IIO_ADISLIB`; SPI IDs distinguish part variants.
Risks/study notes: `adis16136_set_filter()` chooses nearest allowed divisor by walking backward, so requested cutoff may round down; product ID mismatch only warns; debugfs uses `_unsafe` creators.

## `sources/bpf-next/drivers/iio/gyro/adis16260.c`
Purpose: ADIS16260/16265/16250/16255/16251/16266 programmable gyroscope driver using the ADIS library.
Important symbols: per-variant channel tables differentiate inclinometer support (`adis16260_channels` vs `adis16266_channels`); `read_raw`/`write_raw` handle raw, scale, offset, gyro bias/scale calibration, and sample frequency; `adis16260_data` declares delays, diagnostics, and self-test behavior for shared ADIS core.
Dependencies/integration: SPI + ADIS buffer/trigger infrastructure, module namespace `IIO_ADISLIB`; SPI ID table collapses several part numbers onto the same implementation.
Risks/study notes: sample frequency writes mutate `spi->max_speed_hz` based on divider, so bus timing depends on runtime configuration; part differentiation is intentionally incomplete for on-chip filtering.

## `sources/bpf-next/drivers/iio/gyro/adxrs290.c`
Purpose: SPI driver for the dual-axis ADXRS290 gyro with optional hardware data-ready trigger and buffered capture.
Important symbols: identity checks on ADI/MEMS/DEV IDs; cached LPF/HPF indices drive `read_raw`, `write_raw`, and `read_avail`; `adxrs290_trigger_handler()` bulk-reads X/Y/temp into a timestamp-aligned buffer; custom trigger ops manage data-ready output/reset.
Dependencies/integration: SPI, IIO triggered buffer, optional IRQ-backed trigger, OF compatible `adi,adxrs290`; exposes debugfs register access.
Risks/study notes: filter state is cached after probe and on writes rather than re-read every access; raw path uses `iio_device_claim_direct()` to exclude buffer mode; no explicit range validation beyond table lookup.

## `sources/bpf-next/drivers/iio/gyro/adxrs450.c`
Purpose: SPI IIO driver for ADXRS450/453 single-axis gyroscopes.
Important symbols: 32-bit command framing with parity bit generation in `adxrs450_spi_read_reg_16()`/`write_reg_16()`; `adxrs450_initial_setup()` implements a datasheet-style startup handshake and fault register check; channel table differs between 450 and 453 by presence of writable calibration bias.
Dependencies/integration: SPI direct-mode IIO only, no buffer/trigger support; probe selects channel layout from SPI ID `driver_data`.
Risks/study notes: probe registers the IIO device before running `adxrs450_initial_setup()`, so a failing startup path occurs after device registration attempt; startup response checking is strict and may be timing-sensitive.

## `sources/bpf-next/drivers/iio/gyro/bmg160.h`
Purpose: shared public header for BMG160 core plus transport drivers.
Important symbols: exported PM ops `bmg160_pm_ops`, core probe/remove entrypoints.
Integration role: lets I2C and SPI wrappers share one regmap-based core implementation.
Risks/study notes: no local constants here beyond function ABI; transport modules depend on this header for symbol linkage.

## `sources/bpf-next/drivers/iio/gyro/bmg160_core.c`
Purpose: regmap-based core for Bosch BMG160/BMI055/BMI088 gyroscope devices with buffered sampling, motion events, triggers, runtime PM, and mount matrix support.
Important symbols: large register map and tables for sample frequency/filter/range; `bmg160_chip_init()` resets, validates chip ID, sets defaults, and initializes interrupt mode; `read_raw`/`write_raw` expose temp, angular velocity, scale, ODR, and LPF; event path uses any-motion threshold/config APIs; trigger path supports both data-ready and motion triggers.
Dependencies/integration: requires regmap transport, regulators `vdd`/`vddio`, optional IRQs, IIO trigger/buffer/event frameworks, runtime/system PM, and exported symbols for wrapper drivers.
Risks/study notes: some table lookups (`bmg160_set_filter`, `bmg160_get_filter`) assume a matching entry without explicit bounds check after search; power-state transitions are interleaved with mutex locking and autosuspend, so sequencing bugs would affect both raw reads and interrupt enablement.

## `sources/bpf-next/drivers/iio/gyro/bmg160_i2c.c`
Purpose: I2C transport wrapper for the BMG160 core.
Important symbols/configuration: 8-bit reg/val regmap config, ACPI/I2C/OF match tables, PM hook wired to `bmg160_pm_ops`.
Integration role: resolves transport-specific regmap creation and device naming, then delegates everything to `bmg160_core_probe()`/`remove()`.
Risks/study notes: if no I2C device ID exists it falls back to `iio_get_acpi_device_name()`, so ACPI naming quality affects IIO device naming.

## `sources/bpf-next/drivers/iio/gyro/bmg160_spi.c`
Purpose: SPI transport wrapper for the BMG160 core.
Important symbols/configuration: SPI regmap config, SPI/OF match tables, PM hooks via `bmg160_pm_ops`.
Integration role: mirrors the I2C wrapper but always uses SPI device ID `name` for the core.
Risks/study notes: no ACPI path is shown; wrapper is thin, so most behavior and bugs live in the shared core.

## `sources/bpf-next/drivers/iio/gyro/fxas21002c.h`
Purpose: shared header for the FXAS21002C gyroscope family.
Important symbols: full register address map, `enum fxas21002c_fields` used to index `regmap_field` allocations, exported PM ops/core probe/remove prototypes.
Integration role: centralizes field indices used by the core and transport wrappers.
Risks/study notes: field enum order is ABI-like within the driver because `fxas21002c_reg_fields[]` must stay aligned with it.

## `sources/bpf-next/drivers/iio/gyro/fxas21002c_core.c`
Purpose: regmap-field-based core for NXP FXAS21002C with runtime PM, configurable ODR/LPF/HPF/range, regulators, optional data-ready trigger, and buffered capture.
Important symbols: `fxas21002c_reg_fields[]` decomposes register bits into `regmap_field` objects; helper converters map between encoded values and human-visible ODR/filter/range settings; `fxas21002c_write()` temporarily moves the chip to READY before field writes; trigger path timestamps in hard IRQ and performs nested poll in threaded IRQ.
Dependencies/integration: requires transport regmap, regulators `vdd`/`vddio`, IIO trigger/buffer, runtime and system PM, exported namespace `IIO_FXAS21002C`.
Risks/study notes: `F_THS` is mapped onto `FXAS21002C_REG_RT_SRC` rather than `RT_THS`, which looks suspicious from the visible map; trigger probe logs “using INT2” unconditionally after the INT1 check, so the message path is misleading.

## `sources/bpf-next/drivers/iio/gyro/fxas21002c_i2c.c`
Purpose: I2C wrapper for FXAS21002C.
Important symbols/configuration: simple 8-bit regmap config, I2C and OF match tables, PM pointer to shared core ops, namespace import `IIO_FXAS21002C`.
Integration role: transport instantiation only; all sensor logic lives in the core.
Risks/study notes: naming comes directly from `i2c->name`, so platform IDs control the IIO device name.

## `sources/bpf-next/drivers/iio/gyro/fxas21002c_spi.c`
Purpose: SPI wrapper for FXAS21002C.
Important symbols/configuration: SPI regmap config, SPI/OF match tables, PM pointer, namespace import `IIO_FXAS21002C`.
Integration role: mirrors the I2C wrapper and passes SPI ID `name` into the core.
Risks/study notes: again thin; core field mappings and PM behavior dominate runtime behavior.

## `sources/bpf-next/drivers/iio/gyro/hid-sensor-gyro-3d.c`
Purpose: HID Sensor Hub-backed 3-axis gyroscope driver exposing HID usage data as IIO angular-velocity channels.
Important symbols: `gyro_3d_parse_report()` discovers report metadata and adjusts channel `scan_type.realbits`; `gyro_3d_capture_sample()` stores incoming HID samples/timestamp; `gyro_3d_proc_event()` pushes buffered samples once `data_ready` is set; read/write raw paths proxy sampling frequency and hysteresis through HID sensor helpers.
Dependencies/integration: platform driver under HID Sensor Hub, uses shared HID sensor common/trigger support and IIO buffered interface.
Risks/study notes: sample capture casts raw bytes directly to `u32`/`s64`, so it relies on HID helper alignment/endianness conventions; channel bit width is dynamic and derived from report descriptors.

## `sources/bpf-next/drivers/iio/gyro/itg3200_buffer.c`
Purpose: buffer/trigger support layer for the ITG3200 I2C gyroscope.
Important symbols: `itg3200_read_all_channels()` issues a two-message burst read starting at `TEMP_OUT_H`; `itg3200_trigger_handler()` pushes temp+XYZ with timestamp; trigger ops toggle data-ready IRQ enable in `IRQ_CONFIG`.
Dependencies/integration: paired with `itg3200_core.c`, using standard IIO triggered-buffer APIs and manual trigger allocation/requested IRQ.
Risks/study notes: `i2c_transfer()` return value is forwarded directly by `itg3200_read_all_channels()`, so callers treat only negative values as failures and implicitly accept short successful transfers only if transfer count equals 2.

## `sources/bpf-next/drivers/iio/gyro/itg3200_core.c`
Purpose: core ITG3200 I2C driver with raw access, sample-rate control, optional trigger/buffer, mount matrix, and basic suspend/resume.
Important symbols: SMBus/I2C helper functions, `itg3200_initial_setup()` reset/device-ID/full-scale setup, channel layout for temp + XYZ, and sample frequency computed from DLPF mode plus divider.
Dependencies/integration: depends on `linux/iio/gyro/itg3200.h` for register constants/state, optional IRQ path delegated to `itg3200_buffer.c`.
Risks/study notes: TODO comment explicitly says low-pass filter control and PM are incomplete; available scan mask is `0xffffffff`, broader than the defined channel count; raw register reads happen without direct-mode claims, so buffer concurrency relies on simpler driver discipline.

## `sources/bpf-next/drivers/iio/gyro/mpu3050-core.c`
Purpose: full-featured core for MPU-3050 gyroscope with regulators, runtime PM, configurable full-scale/sample rate, optional hardware IRQ trigger with FIFO handling, buffered capture, calibration bias, and exposed I2C passthrough implications.
Important symbols: large register/bit definitions; `mpu3050_start_sampling()` programs PLL, calibration, DLPF/full-scale, and sample divider; `read_raw` powers up, temporarily forces 8 kHz sampling for instantaneous reads, then restores settings; `mpu3050_trigger_handler()` handles both direct register capture and FIFO draining with footer management when using the device’s own IRQ; `mpu3050_hw_init()` reads OTP memory and feeds it to the entropy pool.
Dependencies/integration: regmap transport, regulators `vdd`/`vlogic`, IIO triggered buffer and optional custom trigger, runtime PM, mount matrix, and device properties for IRQ polarity/open-drain.
Risks/study notes: trigger enable path uses `pm_runtime_get_sync()` without obvious error handling rollback; FIFO logic is subtle and timestamp semantics intentionally degrade to `0` once draining no longer matches the interrupt edge; direct raw reads reconfigure sample engine, which can perturb concurrent expectations if used while buffered paths are active.

## `sources/bpf-next/drivers/iio/gyro/mpu3050-i2c.c`
Purpose: I2C transport wrapper plus passthrough I2C-mux exposure for MPU-3050.
Important symbols: regmap config, `mpu3050_i2c_bypass_select()`/`deselect()` power the sensor around downstream mux access, and wrapper probe calls `mpu3050_common_probe()` then optionally registers a one-channel gated mux.
Dependencies/integration: requires I2C block SMBus capability and shared core/PM ops from `mpu3050.h`.
Risks/study notes: mux registration failures are tolerated, so downstream aux-bus support is best-effort; naming requires an I2C device ID and does not use OF `.data`.

## `sources/bpf-next/drivers/iio/gyro/mpu3050.h`
Purpose: shared MPU-3050 header describing driver state and public core APIs.
Important symbols: enums for full-scale and LPF modes, `struct mpu3050` with regulators, trigger/FIFO flags, calibration storage, mount matrix, and passthrough mux pointer; prototypes for common probe/remove and PM ops.
Integration role: defines the core/transport contract and shared in-memory ABI.
Risks/study notes: state fields like `pending_fifo_footer` and `hw_irq_trigger` are essential to FIFO correctness and must stay synchronized with the core logic.

## `sources/bpf-next/drivers/iio/gyro/ssp_gyro_sensor.c`
Purpose: Samsung SSP sensorhub gyroscope consumer exposing 3-axis angular velocity through the generic SSP/IIO framework.
Important symbols: raw IIO ops translate sampling frequency to/from SSP delay units; channel macros come from shared SSP headers; `ssp_process_gyro_data()` delegates frame parsing to `ssp_common_process_data()`.
Dependencies/integration: platform driver layered on Samsung SSP common sensor infrastructure, kfifo buffer setup, and namespace import `IIO_SSP_SENSORS`.
Risks/study notes: direct raw axis reads are not implemented, only sample frequency control; most semantics are inherited from opaque SSP helpers outside this subset.

## `sources/bpf-next/drivers/iio/gyro/st_gyro.h`
Purpose: small shared header for ST gyroscope family drivers.
Important symbols: canonical device-name strings, buffer helper prototypes, and the `ST_GYRO_TRIGGER_SET_STATE` macro which becomes `NULL` when buffers are disabled.
Integration role: ties transport/core/buffer files together and makes buffer support compile-time optional.
Risks/study notes: device-name strings are central for settings lookup in the core and for OF/SPI/I2C wrapper matching.

## `sources/bpf-next/drivers/iio/gyro/st_gyro_buffer.c`
Purpose: buffer glue for ST gyroscopes built on the shared ST sensors framework.
Important symbols: `st_gyro_trig_set_state()` forwards DRDY IRQ toggling to `st_sensors_set_dataready_irq()`, and buffer pre/post hooks enable only requested axes while the buffer runs.
Dependencies/integration: entirely dependent on `st_sensors_*` common helpers and used from `st_gyro_core.c`.
Risks/study notes: error handling in `postenable` restores “all axes enabled” rather than previous mask, which is pragmatic but not state-preserving.

## `sources/bpf-next/drivers/iio/gyro/st_gyro_core.c`
Purpose: common ST gyroscope implementation covering multiple chip variants over I2C/SPI via the ST sensor framework.
Important symbols: `st_gyro_sensors_settings[]` is the key per-chip table defining WAI values, supported names, ODR/full-scale tables, register masks, DRDY routing, and boot times; channels expose XYZ plus timestamp with mount-matrix ext info; `st_gyro_common_probe()` verifies ID, initializes settings, allocates ring/trigger, and registers the device.
Dependencies/integration: deep dependency on `st_sensors` common code for bus access, probe helpers, full-scale/ODR programming, debugfs reg access, and trigger validation; exported namespace `IIO_ST_SENSORS`.
Risks/study notes: many chips share the same WAI and differ only by name table entry, so correct wrapper naming is critical; supported scales differ slightly (`245` vs `250` dps) across variants and are encoded here.

## `sources/bpf-next/drivers/iio/gyro/st_gyro_i2c.c`
Purpose: I2C wrapper for ST gyroscope variants.
Important symbols/configuration: OF match table maps compatibles to device-name strings, `st_sensors_dev_name_probe()` normalizes the runtime name, and wrapper configures transport/power before calling `st_gyro_common_probe()`.
Dependencies/integration: uses ST common I2C helper layer and imports `IIO_ST_SENSORS`.
Risks/study notes: probe success depends on the normalized `client->name` finding a match in `st_gyro_get_settings()`.

## `sources/bpf-next/drivers/iio/gyro/st_gyro_spi.c`
Purpose: SPI wrapper for ST gyroscope variants.
Important symbols/configuration: same pattern as I2C wrapper but uses `spi->modalias`; OF comments note legacy `-gyro` compatible naming for backward compatibility.
Dependencies/integration: uses ST common SPI helper layer and shared gyroscope core.
Risks/study notes: wrapper behavior is name-driven, so modalias/compatible mismatches will prevent settings resolution even if bus transport works.

## `sources/bpf-next/drivers/iio/health/Kconfig`
Purpose: Kconfig menu for health-sensor drivers, specifically heart-rate/pulse-oximeter devices in this subset.
Important configuration: symbols for `AFE4403`, `AFE4404`, `MAX30100`, and `MAX30102` with transport dependencies and selected IIO/regmap buffer helpers.
Integration role: controls module build and feature inclusion for the health subtree.
Risks/study notes: help text exposes module names that users expect; menu nesting separates heart-rate monitors from the broader IIO tree.

## `sources/bpf-next/drivers/iio/health/Makefile`
Purpose: build mapping for the health sensor subtree.
Important symbols/configuration: one object per Kconfig symbol, no multi-object modules in this subset.
Integration role: ties enabled health configs to actual object compilation.
Risks/study notes: alphabetical maintenance convention matches Kconfig.

## `sources/bpf-next/drivers/iio/health/afe4403.c`
Purpose: SPI regmap-based IIO driver for TI AFE4403 heart-rate/pulse-oximeter analog front end, exposing intensity samples plus LED current and TIA gain/capacitance controls.
Important symbols: `afe4403_reg_fields[]` maps LED current and gain/capacitor settings; channel tables separate ADC intensity registers from writable LED current channels; custom sysfs attributes created through `AFE440X_ATTR` expose resistance/capacitance tables; `afe4403_probe()` powers the chip, resets it, writes a fixed timing/programming sequence, then optionally sets up IRQ-triggered buffered capture.
Dependencies/integration: depends on shared `afe440x.h` macros/tables, SPI regmap with 24-bit values, one regulator `tx_sup`, IIO triggered buffer, and OF compatible `ti,afe4403`.
Risks/study notes: `afe4403_read()` toggles device read mode around each access, so mixed concurrent accesses are sensitive to SPI sequencing; default register sequence hardcodes a sampling schedule and analog timing profile, so board-specific tuning is not represented here; sysfs value matching is exact against predefined tables, with no nearest-value rounding.
