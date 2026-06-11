## `sources/bpf-next/drivers/iio/chemical/scd30_core.c`
Core IIO driver for Sensirion SCD30, abstracting transport through `scd30_command_t` and exposing CO2, temperature, humidity, pressure-compensation, calibration, buffered capture, IRQ-triggered reads, and PM hooks. Key symbols are `scd30_probe()`, `scd30_read_meas()`, `scd30_float_to_fp()`, `scd30_trigger_handler()`, `scd30_info`, and `scd30_channels`; configuration limits (`*_MIN/*_MAX/*_DEFAULT`) define accepted sysfs/IIO ranges. It depends on `scd30.h`, IIO trigger/buffer APIs, regulators, completions, and an optional IRQ path; transport drivers only provide command execution and device identity. Risks/study notes: `scd30_read()` returns only `scd30_wait_meas_irq()` in IRQ mode and does not call `scd30_read_meas()`, so direct reads appear incomplete; `CMD_TEMP_OFFSET / 10` in `write_raw()` looks suspicious; float-to-fixed conversion is intentionally approximate and worth checking against datasheet scaling.

## `sources/bpf-next/drivers/iio/chemical/scd30_i2c.c`
I2C transport binding for SCD30, mapping generic core commands to 16-bit wire commands and handling Sensirion CRC8-framed payloads. Important pieces are `scd30_i2c_cmd_lookup_tbl`, `scd30_i2c_command()`, `scd30_i2c_xfer()`, and `scd30_i2c_probe()`; `CMD_STOP_MEAS` and `CMD_RESET` suppress argument bytes. It depends on the core namespace export `scd30_probe`, Linux CRC8 helpers, and `I2C_FUNC_I2C`; integration is a thin adapter with DT match `"sensirion,scd30"`. Risk points are fixed buffer sizing, strict full-length send/recv checks, and the “no repeated start” assumption, which is device-specific and central to correctness.

## `sources/bpf-next/drivers/iio/chemical/scd30_serial.c`
Serial/serdev transport for SCD30, implementing a Modbus-like request/response framing with CRC16 and asynchronous RX completion. Main symbols are `struct scd30_serdev_priv`, `scd30_serdev_command()`, `scd30_serdev_receive_buf()`, and `scd30_serdev_probe()`; command lookup differs from I2C because serial uses different register IDs/opcodes. It depends on the shared core via `scd30_probe`, serdev APIs, firmware-provided IRQ via `fwnode_irq_get()`, and completion-based receive buffering. Study notes: `scd30_serdev_xfer()` always waits for a reply, so core commands must remain strictly request/response; buffer truncation and fixed timeout (`200ms`) are the main transport risks.

## `sources/bpf-next/drivers/iio/chemical/scd4x.c`
Standalone I2C IIO driver for Sensirion SCD40/SCD41 sensors, covering measurement reads, temperature/pressure compensation, ASC/FRC calibration, triggered buffer support, and regulator-backed PM. Important symbols are `enum scd4x_cmd`, `scd4x_read()/write()/write_and_fetch()`, `scd4x_wait_meas_poll()`, `scd4x_info`, `scd4x_channels`, and `scd4x_probe()`. Dependencies are CRC8 helpers, I2C, IIO buffer/trigger plumbing, regulators, and OF matches `"sensirion,scd40"`/`"sensirion,scd41"`; unlike SCD30 this file owns both core logic and transport. Risks: many commands stop/start measurement around access, so timing behavior matters; `CMD_GET_AMB_PRESSURE` shares opcode with `CMD_SET_AMB_PRESSURE`; forced calibration has a dedicated write-then-read path that is easy to regress.

## `sources/bpf-next/drivers/iio/chemical/sen0322.c`
Small regmap-based I2C driver for DFRobot SEN0322 oxygen concentration sensing. Key items are `sen0322_read_data()` (3-byte decimal composition), `sen0322_read_scale()` (calibration coefficient or factory fallback), `sen0322_read_raw()`, and the single `IIO_CONCENTRATION` channel. It depends on regmap over I2C, no triggered/buffered path, and exposes only direct-mode raw plus fractional scale. Study notes: scaling deliberately keeps raw multiplied by 100 to avoid floating point; calibration fallback constants encode atmospheric 20.9% / 120 µA assumptions from the device model.

## `sources/bpf-next/drivers/iio/chemical/sgp30.c`
Combined driver for Sensirion SGP30 and SGPC3 gas sensors, using a background kernel thread to continuously run IAQ initialization/measurement and expose cached IAQ plus on-demand raw gas signals. Important symbols are `sgp_read_cmd()`, `sgp_measure_iaq()`, `sgp_iaq_threadfn()`, `sgp_check_compat()`, `sgp_init()`, and the `sgp_devices` table mapping product to channels. Dependencies include CRC8, I2C, kthreads, IIO direct mode, DT/I2C ID match tables, and sensor feature-set compatibility logic. Risks/study notes: `sgp_probe()` does not check `kthread_run()` for `ERR_PTR`; IAQ reads intentionally return `-EBUSY` during warmup/default-value windows; version gating is strict and tied to feature-set bit decoding macros.

## `sources/bpf-next/drivers/iio/chemical/sgp40.c`
I2C driver for Sensirion SGP40 that exposes raw resistance and a derived VOC index computed locally from a configurable sigmoid model. Key symbols are `sgp40_exp()` (fixed-point Taylor approximation), `sgp40_calc_voc()`, `sgp40_measure_resistance_raw()`, `sgp40_read_raw()/write_raw()`, and default compensation state in `sgp40_probe()`. Dependencies are CRC8, I2C, mutex protection for temperature/humidity/calibration state, and direct-mode IIO only. Study notes: VOC is intentionally approximate and device-vendor-algorithm-inspired rather than using the official full library; fixed-point stability, exponent overflow control, and user-provided temp/RH compensation are the main areas to scrutinize.

## `sources/bpf-next/drivers/iio/chemical/sps30.c`
Transport-agnostic core for Sensirion SPS30 particulate matter sensors, built around `struct sps30_ops` and exposing PM1/PM2.5/PM4/PM10 as processed values plus fan cleaning controls and cleaning-period sysfs. Important functions are `sps30_float_to_int_clamped()`, `sps30_do_meas()`, `sps30_do_reset()`, `sps30_trigger_handler()`, `sps30_read_raw()`, and `sps30_probe()`. It depends on `sps30.h`, IIO triggered-buffer support, and transport implementations providing measurement/reset/info callbacks. Risks/study notes: the core keeps a simple internal reset/measuring state machine; values clamp at `SPS30_MAX_PM`; cleaning period writes force a reset to refresh readable state.

## `sources/bpf-next/drivers/iio/chemical/sps30.h`
Shared interface for SPS30 transports. `struct sps30_ops` defines the transport ABI the core relies on, while `struct sps30_state` carries the mutex, device pointer, state flag, transport-private `priv`, and ops table. Integration role is central: both I2C and serial bindings pass an ops instance into `sps30_probe()`. Study note: `priv` exists specifically because serdev lacks an independent driver-data slot once IIO owns `dev->driver_data`.

## `sources/bpf-next/drivers/iio/chemical/sps30_i2c.c`
I2C binding for SPS30, implementing command encoding, per-word CRC8 expansion/stripping, readiness polling, info reads, and ops required by the core. Key symbols are `sps30_i2c_command()`, `sps30_i2c_read_meas()`, `sps30_i2c_show_info()`, and `sps30_i2c_ops`. It depends on `sps30_probe()`, `I2C_FUNC_I2C`, CRC8 table setup, and the sensor’s “no repeated start” behavior. Risks: fixed 1-second sleep before checking measurement readiness trades simplicity for latency; reset recovery intentionally sends a stop command to heal bus glitches.

## `sources/bpf-next/drivers/iio/chemical/sps30_serial.c`
Serdev binding for SPS30, implementing framed serial protocol with byte stuffing, checksum validation, and asynchronous frame assembly before forwarding ops to the shared core. Important pieces are `struct sps30_serial_priv`, frame helpers (`sps30_serial_put_byte/get_byte/prep_frame/calc_chksum`), `sps30_serial_command()`, `sps30_serial_receive_buf()`, and `sps30_serial_ops`. Dependencies are serdev, completions, the shared core, and a strict frame format with SOF/EOF `0x7e`. Study notes: the receiver unescapes on the fly and marks completion at EOF; empty read-measure frames are interpreted as “not ready” and mapped to `-ETIMEDOUT`.

## `sources/bpf-next/drivers/iio/chemical/sunrise_co2.c`
I2C/regmap driver for Senseair Sunrise CO2 sensors with a custom wake-before-access SMBus sequence, direct CO2/temperature reads, error-status reporting, and calibration trigger sysfs. Key symbols are the custom `sunrise_regmap_bus` read/write hooks, `sunrise_read_word()/write_word()`, `sunrise_calibrate()`, `sunrise_error_status_read()`, `sunrise_channels`, and `sunrise_probe()`. Dependencies are SMBus block/byte access, regmap, IIO ext-info, bus segment locking, and optional `I2C_M_IGNORE_NAK` support to hide expected wakeup NAKs. Risks/study notes: correct wakeup sequencing is essential; calibration uses a long poll timeout with undocumented timing; error status is exposed as a string list, not per-bit attributes.

## `sources/bpf-next/drivers/iio/chemical/vz89x.c`
Driver for SGX Sensortech VZ89X/VZ89TE VOC sensors with shared logic and chip-specific frame validation. Important symbols are `struct vz89x_chip_data`, validation helpers `vz89x_measurement_is_valid()`/`vz89te_measurement_is_valid()`, transfer backends `vz89x_i2c_xfer()` and `vz89x_smbus_xfer()`, cache/rate-limiting in `vz89x_get_measurement()`, and resistance decoding in `vz89x_get_resistance_reading()`. Dependencies are I2C or SMBus fallback, IIO direct mode, chip match data from OF/I2C IDs, and once-per-second polling discipline. Study notes: cached data is considered stale/invalid with `-EAGAIN`; validity checks rely on protocol quirks rather than explicit status registers, so vendor behavior changes would be fragile.

## `sources/bpf-next/drivers/iio/common/Kconfig`
Top-level Kconfig aggregator for IIO common subdirectories. It has no logic beyond `source` inclusion order for `cros_ec_sensors`, `hid-sensors`, `inv_sensors`, `ms_sensors`, `scmi_sensors`, `ssp_sensors`, and `st_sensors`. Integration role is menu composition for shared IIO infrastructure. Study note: changes here affect visibility only, not linkage.

## `sources/bpf-next/drivers/iio/common/Makefile`
Build aggregator for IIO common modules. It emits each common subdirectory unconditionally into `obj-y`, relying on subdirectory-local `obj-$(CONFIG_...)` for actual object selection. Integration role is purely structural. Study note: alphabetical ordering is documented and appears to be maintained.

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/Kconfig`
Kconfig entries for ChromeOS EC IIO support: core library, contiguous 3-axis sensors, lid-angle, and activity sensors. Dependencies tie the stack to `CROS_EC_SENSORHUB`, `SYSFS`, and IIO buffer support; `IIO_CROS_EC_SENSORS_CORE` selects `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER`. Integration role is feature partitioning between shared core and three consumer drivers. Study note: help text indicates virtual/event-style sensors coexist with standard sensor channels.

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/Makefile`
Build rules for ChromeOS EC sensor modules. `cros-ec-sensors-core` is a multi-object module (`cros_ec_sensors_core.o` plus tracepoints), while other drivers are independent objects gated by their configs. Integration is straightforward: consumers link against exported core symbols. Risk is low; changes mostly affect module composition.

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_activity.c`
IIO event driver for EC-reported activities such as body detection and significant motion. Key symbols are event spec tables, `cros_ec_activity_sensors_read_raw()` for proximity state, event config readers/writers using `MOTIONSENSE_CMD_*ACTIVITY`, `cros_ec_activity_push_data()` translating EC events to IIO events, and dynamic channel construction in probe. Dependencies include `cros_ec_sensors_core`, EC command protocol structs, event APIs, and a sensorhub FIFO callback path rather than standard sampled data. Study notes: only known activities are materialized; unknown activity IDs are skipped with warnings, so ABI follows current EC enum knowledge.

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_lid_angle.c`
Simple IIO driver for ChromeOS EC lid-angle reporting. Important symbols are `cros_ec_sensors_read_lid_angle()`, `cros_ec_lid_angle_read()`, a fixed two-channel layout (angle + timestamp), and probe setup using `cros_ec_sensors_core_init()` plus triggered buffer capture. Dependencies are the core helper library and `MOTIONSENSE_CMD_LID_ANGLE`; it is a virtual sensor distinct from the axis-based drivers. Study note: buffer capture is inherited from core, but direct reads just query the EC synchronously under `cmd_lock`.

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors.c`
Main 3-axis ChromeOS EC sensor driver for accel/gyro/mag, building per-axis channels and delegating common ODR/range/buffer logic to the core. Key functions are `cros_ec_sensors_read()`, `cros_ec_sensors_write()`, dynamic channel initialization in probe, and the selection between LPC shared-memory reads and host-command reads. Dependencies are `cros_ec_sensors_core`, EC motion-sense commands, IIO buffer interfaces, and per-sensor platform device IDs. Risks/study notes: calibration scale fallback handles older EC firmwares specially; magnetic sensors cannot set range; correctness of `scan_index` alignment with EC axis order is foundational.

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_core.c`
Shared infrastructure for ChromeOS EC sensor IIO drivers: host-command transport, buffer setup, sample-frequency/sysfs plumbing, FIFO integration, LPC shared-memory safe reads, calibration helpers, PM resume range restore, and sensorhub callback registration. Important symbols include `cros_ec_sensors_core_init()`, `cros_ec_sensors_core_register()`, `cros_ec_motion_send_host_cmd()`, `cros_ec_sensors_read_lpc()`, `cros_ec_sensors_read_cmd()`, `cros_ec_sensors_capture()`, and exported ext-info tables. Dependencies are broad: EC command protocol, sensorhub APIs, IIO kfifo/trigger paths, tracepoints, and device feature probing. Study notes: this file is the behavioral center of the ChromeOS stack; the LPC path uses busy/sample-id stability checks to avoid torn reads, while FIFO-capable devices bypass software triggers entirely.

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_trace.c`
Tracepoint definition unit for ChromeOS EC motion-sense commands. Its main job is generating `CREATE_TRACE_POINTS` and a symbolic command-name table `MOTIONSENSE_CMDS` consumed by the header-defined trace event. Dependency is solely the companion trace header. Integration role is observability, not runtime sensor logic.

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_trace.h`
Trace event declaration for `cros_ec_motion_host_cmd`, capturing command ID, sensor ID, input data, return code, and response value. Important details are the `TRACE_SYSTEM cros_ec`, the event field mapping, and `TRACE_INCLUDE_PATH/FILE` that make out-of-tree relative inclusion work during trace generation. It depends on EC motion-sense structs and Linux tracepoint infrastructure. Study note: only `sensor_odr` fields are printed generically, so some commands will have less semantically rich tracing.

## `sources/bpf-next/drivers/iio/common/hid-sensors/Kconfig`
Kconfig for HID sensor common code and trigger support. `HID_SENSOR_IIO_COMMON` depends on `HID_SENSOR_HUB`, while `HID_SENSOR_IIO_TRIGGER` additionally depends on `IIO_BUFFER` and selects trigger infrastructure. Integration role is splitting shared attribute parsing from buffering/trigger runtime. Study note: trigger support is optional even when common attribute code is present.

## `sources/bpf-next/drivers/iio/common/hid-sensors/Makefile`
Build file for HID sensor common modules. It creates `hid-sensor-iio-common.o` from `hid-sensor-attributes.o` and separately builds `hid-sensor-trigger.o` behind its config. Integration is standard Kbuild composition. No runtime logic here.

## `sources/bpf-next/drivers/iio/common/hid-sensors/hid-sensor-attributes.c`
Large helper library for HID sensor IIO drivers covering unit conversion, VTF encoding/decoding, polling/report-interval handling, hysteresis attributes, timestamp scaling, report latency support, and discovery of common HID feature fields. Important symbols are `unit_conversion[]`, `convert_from_vtf_format()`, `convert_to_vtf_format()`, `hid_sensor_format_scale()`, `hid_sensor_parse_common_attributes()`, and the many exported `hid_sensor_*` helpers. Dependencies are HID sensor-hub APIs and IIO value formatting conventions; consumer drivers reuse this instead of duplicating HID parsing. Risks/study notes: unit/exponent handling is subtle and central to ABI correctness; several helpers interpret negative returned feature values as invalid, which is a policy choice rather than transport failure.

## `sources/bpf-next/drivers/iio/common/hid-sensors/hid-sensor-trigger.c`
Shared trigger/buffer/power-management support for HID sensor IIO devices. Key functions are `_hid_sensor_power_state()`, public `hid_sensor_power_state()`, `hid_sensor_setup_trigger()`, `hid_sensor_remove_trigger()`, buffer pre/post enable hooks, report-latency sysfs helpers, and PM callbacks in `hid_sensor_pm_ops`. Dependencies include HID sensor-hub feature set/get operations, runtime PM, kfifo buffers, IIO triggers, and the attribute helper library namespace. Study notes: it intentionally creates a trigger even with kfifo buffering to preserve legacy userspace expectations around `current_trigger`; state is reference-counted to support multiple users.

## `sources/bpf-next/drivers/iio/common/hid-sensors/hid-sensor-trigger.h`
Header exposing trigger/power-management helpers for HID sensor drivers. It declares `hid_sensor_setup_trigger()`, `hid_sensor_remove_trigger()`, `hid_sensor_power_state()`, and `hid_sensor_pm_ops`, and pulls in PM headers. Integration role is narrow but necessary across HID sensor drivers. No risky logic beyond ABI consistency.

## `sources/bpf-next/drivers/iio/common/inv_sensors/Kconfig`
Single tristate config gate for the InvenSense timestamp helper library. It is intentionally silent/no-prompt, implying selection by dependent drivers. Integration role is purely dependency wiring. Study note: presence as a standalone common module suggests multiple consumers outside this subset.

## `sources/bpf-next/drivers/iio/common/inv_sensors/Makefile`
Builds `inv_sensors_timestamp.o` when `CONFIG_IIO_INV_SENSORS_TIMESTAMP` is enabled. It is a one-object common library. No behavioral content. Integration is straightforward.

## `sources/bpf-next/drivers/iio/common/inv_sensors/inv_sensors_timestamp.c`
Timestamp reconstruction/filtering helper for InvenSense sensors, tracking chip-period estimates, ODR changes, FIFO timing, interrupt intervals, and jitter bounds. Important symbols are `inv_sensors_timestamp_init()`, `inv_sensors_timestamp_update_odr()`, `inv_sensors_timestamp_interrupt()`, `inv_sensors_timestamp_apply_odr()`, and the accumulator helper `inv_update_acc()`. Dependencies are its public header/types, math64 helpers, and consumers that provide chip timing characteristics plus FIFO metadata. Study notes: the algorithm smooths chip clock estimates using a ring buffer and reanchors timestamps when ODR changes; correctness depends on sane jitter bounds and sample counts from the consumer driver.

## `sources/bpf-next/drivers/iio/common/ms_sensors/Kconfig`
Silent tristate Kconfig for Measurement Specialties shared I2C helpers. It exists to be selected by concrete sensor drivers rather than user-chosen directly. Integration role is library enablement only. No runtime behavior.

## `sources/bpf-next/drivers/iio/common/ms_sensors/Makefile`
Build rule for the Measurement Specialties common I2C helper object `ms_sensors_i2c.o`. Standard single-library Makefile entry. Integration is only via `CONFIG_IIO_MS_SENSORS_I2C`. No logic.

## `sources/bpf-next/drivers/iio/common/ms_sensors/ms_sensors_i2c.c`
Shared I2C algorithms for several Measurement Specialties sensors: reset, PROM reads, ADC conversions, serial-number reads, resolution/heater/battery sysfs support, humidity/temperature conversions, PROM CRC, and temperature/pressure compensation. Important symbols are `ms_sensors_convert_and_read()`, `ms_sensors_read_serial()`, `ms_sensors_ht_read_temperature()`, `ms_sensors_ht_read_humidity()`, `ms_sensors_tp_read_prom()`, and `ms_sensors_read_temp_and_pressure()`. Dependencies are the companion header data structs, I2C/SMBus helpers, and consumer-specific resolution indices/hardware descriptors. Study notes: this file carries most of the numeric datasheet logic; CRC/compensation paths are reusable but fragile, so consumers must pass correct PROM layouts and conversion commands.

## `sources/bpf-next/drivers/iio/common/ms_sensors/ms_sensors_i2c.h`
Public header for the Measurement Specialties helper library. It defines lightweight device structs (`ms_ht_dev`, `ms_tp_hw_data`, `ms_tp_dev`), the PROM word count constant, and function prototypes for all shared helpers. Integration role is to normalize consumer driver state layouts around the common conversion code. Study note: struct fields are minimal and intentionally leave sensor-specific policy to callers.

## `sources/bpf-next/drivers/iio/common/scmi_sensors/Kconfig`
Menu entry for the SCMI-backed IIO driver. `IIO_SCMI` depends on `ARM_SCMI_PROTOCOL` and selects IIO buffer/kfifo support. Integration role is enabling a generic accelerometer/gyroscope bridge over the SCMI sensor protocol. Study note: indentation appears inconsistent on `depends on`/`select` lines, but semantics are clear.

## `sources/bpf-next/drivers/iio/common/scmi_sensors/Makefile`
Build file that produces `scmi_iio.o` behind `CONFIG_IIO_SCMI`. No additional composition logic. Integration is a single-driver common module. No runtime concerns.

## `sources/bpf-next/drivers/iio/common/scmi_sensors/scmi_iio.c`
Generic SCMI sensor-to-IIO bridge for 3-axis accelerometer and gyroscope sensors, with notifier-driven buffered capture, direct raw reads, and writable sampling-frequency derived from SCMI interval encoding. Important symbols are `struct scmi_iio_priv`, `scmi_iio_sensor_update_cb()`, `scmi_iio_set_odr_val()/get_odr_val()`, `scmi_iio_read_channel_data()`, `scmi_alloc_iiodev()`, and `scmi_iio_dev_probe()`. Dependencies include SCMI sensor protocol ops, notifier registration, IIO kfifo buffers, and per-axis metadata from `scmi_sensor_info`; only 3-axis accel/gyro types are accepted. Risks/study notes: interval conversion math is nontrivial and string-length based when choosing exponent/multiplier; registration loop may create multiple IIO devices from one SCMI node, but probe returns the last registration status.

## `sources/bpf-next/drivers/iio/common/ssp_sensors/Kconfig`
Kconfig for Samsung SSP sensorhub support and its shared IIO commons. `IIO_SSP_SENSORHUB` depends on SPI and selects `MFD_CORE`; `IIO_SSP_SENSORS_COMMONS` depends on the sensorhub config and selects buffer/kfifo support. Integration role is separating the transport hub from IIO helper code. Study note: this subset only includes the header/Makefile side, not the corresponding `.c` implementations.

## `sources/bpf-next/drivers/iio/common/ssp_sensors/Makefile`
Build rules for Samsung SSP pieces. `sensorhub.o` is a multi-object module from `ssp_dev.o` and `ssp_spi.o`, and `ssp_iio.o` provides the common IIO layer. Integration is conventional Kbuild aggregation. No behavioral logic is present here.

## `sources/bpf-next/drivers/iio/common/ssp_sensors/ssp.h`
Primary internal header for Samsung SSP sensorhub support, defining protocol constants, state enums, command IDs, board metadata, and the large `struct ssp_data` shared by hub/IIO code. Important content includes AP↔SSP command opcodes, sensorhub firmware/update state enums, `struct ssp_sensorhub_info`, and prototypes like `ssp_command()`, `ssp_send_instruction()`, and `ssp_queue_ssp_refresh_task()`. Dependencies are GPIO, SPI, IIO, and a separate public `linux/iio/common/ssp_sensors.h` header. Study notes: this file is effectively the protocol map for the SSP stack; many fields in `ssp_data` are synchronization-sensitive and indicate firmware download/reset/watchdog complexity even though implementations are outside this prompt.
