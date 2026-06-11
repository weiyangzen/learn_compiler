## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_trigger.c`
Purpose: trigger/FIFO control for Invensense MPU60x0/9x50 IIO devices, including scan-mask decoding, runtime power transitions, FIFO enable/disable, and threaded IRQ handling. Key symbols are `inv_scan_query_*`, `inv_mpu6050_prepare_fifo()`, `inv_mpu6050_set_enable()`, and the two-stage IRQ path `inv_mpu6050_interrupt_timestamp()` / `inv_mpu6050_interrupt_handle()`. Dependencies are the shared `inv_mpu6050_state`, `regmap`, PM runtime, and IIO trigger/event APIs; integration role is to turn selected accel/gyro/temp/magnetometer channels into buffered trigger-driven capture. Risks/study notes: behavior differs by `chip_type`, `active_scan_mask == NULL` is a special “trigger-only” path, WoM and data-ready IRQs share handling, and error paths rely on balanced `pm_runtime_put_autosuspend()`.

## `sources/bpf-next/drivers/iio/imu/kmx61.c`
Purpose: full IIO driver for the KMX61 accelerometer/magnetometer, with raw reads, scale/ODR configuration, buffered triggers, motion events, and runtime PM. Important state lives in `struct kmx61_data`; notable helpers are `kmx61_set_mode()`, `kmx61_set_odr()`, `kmx61_set_power_state()`, `kmx61_setup_new_data_interrupt()`, and `kmx61_setup_any_motion_interrupt()`, while channel macros encode 12-bit accel and 14-bit magnetometer layouts. Dependencies are SMBus I2C access, IIO core/trigger/buffer/event APIs, and PM runtime; integration splits the chip into two `iio_dev` instances plus three triggers (`acc_dready`, `mag_dready`, `any-motion`). Risks/study notes: many register writes require both engines in standby first, PM state (`acc_ps`/`mag_ps`) and hardware standby state (`acc_stby`/`mag_stby`) are tracked separately, IRQ top-half polls triggers while threaded bottom-half emits threshold events, and some state transitions short-circuit when motion events and motion trigger interact.

## `sources/bpf-next/drivers/iio/imu/smi240.c`
Purpose: SPI IIO driver for Bosch SMI240 exposing temp, accel, and gyro with direct reads and triggered buffered capture. Key implementation points are the custom 32-bit OOF SPI protocol in `smi240_regmap_spi_read/write()`, CRC3 validation via `smi240_crc3()`, post-reset soft configuration in `smi240_soft_config()`, and capture-mode dependent buffered reads in `smi240_trigger_handler()`. Dependencies are regmap over a custom SPI bus, IIO triggered buffers, and Bosch-specific register/CRC framing; integration is a single `iio_dev` with configurable low-pass bandwidth per sensor type. Risks/study notes: chip ID mismatch only logs and does not fail probe, filter reconfiguration forces soft reset because soft config becomes write-locked, `capture` toggles protocol behavior during buffer reads, and the OOF read path assumes exact 1-byte register / 2-byte value transactions.

## `sources/bpf-next/drivers/iio/imu/smi330/Kconfig`
Purpose: build-time entry points for the Bosch SMI330 family. `CONFIG_SMI330` is a shared hidden core selected by `SMI330_I2C` and `SMI330_SPI`, and it pulls in `IIO_BUFFER` plus `IIO_TRIGGERED_BUFFER`; bus drivers additionally select the appropriate regmap backend. Integration role is to split transport modules from the reusable core. Risk/study note: no direct user prompt for the core symbol, so enablement is transport-driven.

## `sources/bpf-next/drivers/iio/imu/smi330/Makefile`
Purpose: object composition for the SMI330 driver set. `smi330_core.o` is built for `CONFIG_SMI330`, while transport shims are emitted separately as `smi330_i2c.o` and `smi330_spi.o`. Integration role is standard Linux kernel layering: shared core plus per-bus frontends.

## `sources/bpf-next/drivers/iio/imu/smi330/smi330.h`
Purpose: tiny shared ABI between SMI330 core and bus drivers. It defines scan indexes, exports `smi330_regmap_config`, and declares `smi330_core_probe()`. Study note: `SMI330_SCAN_LEN = SMI330_SCAN_TIMESTAMP` means the buffered bulk-read length intentionally excludes the soft timestamp channel.

## `sources/bpf-next/drivers/iio/imu/smi330/smi330_core.c`
Purpose: main Bosch SMI330 logic for channel definition, config read/write, reset/init, IRQ setup, trigger control, and buffered acquisition. Important symbols are the attribute tables (`smi330_*_attr`), config helpers `smi330_get/set_sensor_config()`, IRQ path `smi330_irq_thread_handler()`, trigger handler `smi330_trigger_handler()`, and probe entry `smi330_core_probe()`. Dependencies are regmap, fwnode IRQ naming (`INT1`/`INT2`), IIO triggered buffers, and exported namespace `IIO_SMI330`; integration is a single accel+gyro+temp `iio_dev` that can run in polling or data-ready-trigger mode. Risks/study notes: chip ID mismatch is non-fatal, `regmap_bulk_read(..., SMI330_SCAN_LEN)` assumes contiguous accel+gyro register layout and excludes temp from buffered capture, config writes validate via `ERR_REG`, and IRQ polarity/latch mode is inferred from Linux IRQ trigger type plus optional `drive-open-drain`.

## `sources/bpf-next/drivers/iio/imu/smi330/smi330_i2c.c`
Purpose: I2C transport adapter for SMI330 using a custom regmap bus because reads include two dummy bytes. Key symbols are `SMI330_NUM_DUMMY_BYTES`, `smi330_regmap_i2c_read()`, and `smi330_i2c_probe()`. Dependencies are raw `i2c_transfer`, SMBus block writes, shared `smi330_regmap_config`, and `smi330_core_probe()`. Risk/study note: the receive buffer size is tied to `SMI330_SCAN_LEN`, so any scan-layout expansion would need transport-side buffer auditing too.

## `sources/bpf-next/drivers/iio/imu/smi330/smi330_spi.c`
Purpose: SPI transport adapter for SMI330. It provides a regmap SPI bus where reads prepend a pad byte and set `read_flag_mask = 0x80`, then hands off to `smi330_core_probe()`. Study note: this file is intentionally thin; all sensor semantics live in the core.

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/Kconfig`
Purpose: Kconfig surface for the large ST LSM6DSx family across I2C/SPI/I3C. `IIO_ST_LSM6DSX` selects buffer infrastructure, while each bus symbol depends on the transport and selects the matching regmap backend. Integration role is broad family coverage under one core plus bus modules. Risk/study note: the supported-device list is long and reflected later by large per-chip tables, so config correctness depends on those IDs remaining synchronized.

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/Makefile`
Purpose: build graph for the LSM6DSx driver family. The main module `st_lsm6dsx.o` is composed from `core`, `buffer`, and `shub`, with separate bus frontends for I2C/SPI/I3C. Integration role: common feature logic is centralized and exported via namespace `IIO_LSM6DSX`.

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx.h`
Purpose: the core internal contract for all LSM6DSx family files. It defines device names/IDs, channel macros, FIFO/timestamp/shub/event configuration structs, runtime state structs (`st_lsm6dsx_sensor`, `st_lsm6dsx_hw`), helper wrappers that serialize page access, and exported cross-file APIs. Dependencies/integration are extensive: core, FIFO, sensor-hub, bus drivers, regulators, mount-matrix helpers, and external slave support all pivot around these structs. Risks/study notes: many per-chip behaviors are table-driven through `st_lsm6dsx_settings`; understanding this header is prerequisite for tracing almost every later code path.

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_buffer.c`
Purpose: FIFO/buffer engine for LSM6DSx, handling both legacy pattern FIFOs and newer tagged FIFOs, plus watermark/decimator management. Key logic sits in `st_lsm6dsx_update_decimators()`, `st_lsm6dsx_update_fifo()`, `st_lsm6dsx_read_fifo()`, `st_lsm6dsx_read_tagged_fifo()`, and watermark sysfs handling for `hwfifo_odr`. Dependencies are the settings tables from the header, IIO kfifo buffer helpers, and sensor-hub/ext-sensor presence; integration role is to bridge hardware FIFO layouts into per-sensor IIO pushes with corrected timestamps. Risks/study notes: FIFO parsing is highly format-specific, timestamp reset heuristics differ between 24-bit and 32-bit timestamped parts, discard counts depend on ODR and `drdy_mask` support, and external sensors are folded into FIFO patterns only when configured.

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_core.c`
Purpose: main family driver for ST LSM6DSx/ISM330/ASM330 variants, including static per-chip settings tables, probe/init/reset flow, raw I/O, event handling, IRQ/FIFO orchestration, software-trigger fallback, PM suspend/resume, and device registration. Important symbols are the huge `st_lsm6dsx_sensor_settings[]` table, `st_lsm6dsx_check_whoami()`, `st_lsm6dsx_set_odr()`, event helpers (`st_lsm6dsx_*event*`), `st_lsm6dsx_init_device()`, `st_lsm6dsx_irq_setup()`, and exported `st_lsm6dsx_probe()`. Dependencies are regmap, regulators, mount-matrix helpers, IIO events/buffers, optional sensor-hub support, platform data / firmware properties, and the buffer/shub companion files. Risks/study notes: most behavior is data-driven by the settings table, accel can become a dependency clock source for external slaves, IRQ routing and wake-event enablement are intertwined, and fallback to software-triggered buffers happens when no IRQ or no hardware FIFO exists.

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_i2c.c`
Purpose: I2C frontend for the LSM6DSx core. It resolves `hw_id` from OF/ACPI/I2C ID tables, creates an 8-bit regmap, and calls `st_lsm6dsx_probe()`. Integration role is straightforward transport binding for the broad chip list. Risk/study note: `hw_id` must be present from match data or device ID; otherwise probe hard-fails with `-EINVAL`.

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_i3c.c`
Purpose: I3C transport frontend for a narrow subset of LSM6DSx devices. It matches by vendor/product IDs, creates an 8-bit I3C regmap, and calls `st_lsm6dsx_probe()` with `irq = 0`, implying software-trigger fallback unless the core can do more without an IRQ. Study note: only `LSM6DSO` and `LSM6DSR` are enumerated here.

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_shub.c`
Purpose: sensor-hub support for external I2C slaves behind the IMU’s embedded controller, currently oriented around magnetometers. Important symbols are the external device table `st_lsm6dsx_ext_dev_table`, the SLV0 one-shot read/write helpers, `st_lsm6dsx_shub_set_enable()`, `st_lsm6dsx_shub_read_raw()/write_raw()`, and `st_lsm6dsx_shub_probe()`. Dependencies are accelerometer-triggered hub transactions, page switching, external-device config tables, and core FIFO integration via external sensor IDs. Risks/study notes: hub transactions are serialized through `page_lock` and depend on accel ODR timing, channel configuration for FIFO reads is dynamic and sensitive to enabled external devices, and only devices present in the static table are discoverable.

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_spi.c`
Purpose: SPI frontend for the LSM6DSx family. It uses standard SPI regmap with 8-bit registers/values, resolves the chip by SPI ID or OF match, and delegates to `st_lsm6dsx_probe()`. Study note: unlike some other transport shims in this set, there is no custom frame logic here.

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/Kconfig`
Purpose: Kconfig for the older ST LSM9DS0 / LSM303D combined IMU driver. The core depends on `SYSFS`, excludes older LIS3 accel/magn drivers, and selects the shared ST accel/magn libraries; bus frontends then select per-bus ST helper layers and regmap backends. Integration role is as a wrapper around generic ST sensor subsystems rather than a fully custom IIO implementation.

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/Makefile`
Purpose: object layout for the LSM9DS0 wrapper driver. `st_lsm9ds0_core.o` is the shared logic, with separate I2C and SPI frontends. Study note: this mirrors the “thin bus shim + common core” pattern seen elsewhere, but the core here mainly delegates into external ST sensor libraries.

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0.h`
Purpose: small shared header for the LSM9DS0 wrapper. `struct st_lsm9ds0` stores the device, name, IRQ, child accel/magn `iio_dev`s, and regulator handles, and `st_lsm9ds0_probe()` is the common entry point. Integration role is just enough shared state for the bus frontends and the common probe.

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_core.c`
Purpose: core wrapper that instantiates separate accel and magnetometer IIO devices using the generic ST sensor frameworks. Key functions are `st_lsm9ds0_probe_accel()`, `st_lsm9ds0_probe_magn()`, and exported `st_lsm9ds0_probe()`, which also bulk-enables optional regulators first. Dependencies are `st_accel_get_settings()`, `st_magn_get_settings()`, `st_accel_common_probe()`, and `st_magn_common_probe()` from external ST IIO support code. Risks/study notes: this file does not define channel/register behavior itself, so investigation of runtime semantics must continue into the shared ST sensor libraries.

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_i2c.c`
Purpose: I2C frontend for the LSM9DS0/LSM303D IMU wrapper. It normalizes the device name with `st_sensors_dev_name_probe()`, allocates the wrapper struct, creates an 8-bit regmap with `read_flag_mask = 0x80`, and calls the shared core probe. Study note: OF and ACPI match data provide only names, not numeric hardware IDs.

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_spi.c`
Purpose: SPI frontend for the same wrapper driver. It mirrors the I2C path but uses `devm_regmap_init_spi()` and a SPI-specific `read_flag_mask = 0xc0`, then delegates to `st_lsm9ds0_probe()`. Risk/study note: name resolution again feeds the generic ST accel/magn settings lookup, so modalias correctness matters.

## `sources/bpf-next/drivers/iio/industrialio-acpi.c`
Purpose: generic IIO ACPI helpers, mainly mount-matrix parsing and a backward-compatibility helper for ACPI-derived device names/data. `iio_read_acpi_mount_matrix()` evaluates a firmware method like `ROTM`, expects a 3-string package with integer triplets, validates each element is `-1/0/1`, and stores string pointers in `orientation->rotation`; `iio_get_acpi_device_name_and_data()` wraps ACPI match lookup. Dependencies are ACPI core APIs and IIO mount-matrix structs; integration role is used by sensor drivers such as LSM6DSx to consume firmware orientation data. Risks/study notes: the matrix parser is strict about package format, silently returns `false` for missing methods, and is tied to Microsoft’s non-standard ACPI sensor extension format rather than generic ACPI spec behavior.
