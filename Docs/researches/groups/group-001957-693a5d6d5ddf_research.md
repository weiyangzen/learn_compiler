## `sources/bpf-next/drivers/iio/light/vl6180.c`
- Purpose: IIO I2C driver for ST VL6180 light, distance, and proximity sensing; supports direct reads plus triggered-buffer mode when an IRQ exists.
- Important symbols/config: `vl6180_data`, `vl6180_chan_regs_table`, raw I2C helpers, `vl6180_measure()`, per-channel `read_raw`/`write_raw`, ALS gain/integration-time tables, triggered-buffer hooks, OF/I2C IDs. Dependencies/integration: Linux I2C, mutex/completion, IIO core, trigger/buffer APIs. Risks/study notes: buffer enable/disable starts only the first active channel; `completion` is reinitialized in direct-read path but initialized only in IRQ probe path; TODOs explicitly leave IRQ events/continuous mode/hardware buffer incomplete.

## `sources/bpf-next/drivers/iio/light/zopt2201.c`
- Purpose: IIO I2C/SMBus driver for IDT ZOPT2201 ALS and UVB sensing with selectable gain/resolution and a derived UV index processed value.
- Important symbols/config: `zopt2201_data`, gain/resolution/scale tables, `zopt2201_read()` polling conversion path, `read_raw`/`write_raw`, sysfs availability attributes for integration time and ALS/UVB scales. Dependencies/integration: SMBus block reads, mutex serialization, IIO per-channel raw/scale/int-time ABI. Risks/study notes: no interrupt support and raw ALS/UVB “mode” exposure per file TODO; conversion waits can be long at high resolution and are synchronous.

## `sources/bpf-next/drivers/iio/magnetometer/Kconfig`
- Purpose: build-time menu for IIO magnetometer drivers and transport splits.
- Important symbols/config: per-driver `config` entries, transport dependencies (`I2C`, `SPI`, `I3C_OR_I2C`, `OF`, `GPIOLIB`), and feature selects like `REGMAP_*`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`. Integration role: controls which driver objects from the Makefile are compiled and what common subsystems get selected. Risks/study notes: some entries are compatibility/deprecation shims (`AK09911` selects `AK8975`); several drivers are split into core plus bus-specific frontends.

## `sources/bpf-next/drivers/iio/magnetometer/Makefile`
- Purpose: maps magnetometer Kconfig symbols to object files and composite modules.
- Important symbols/config: `obj-$(CONFIG_...)`, composite `st_magn-y`, and separate I2C/SPI frontends for shared cores (`bmc150`, `hmc5843`, `rm3100`). Integration role: build glue matching the Kconfig structure. Risks/study notes: shared-core modules rely on symbol namespaces/imports and must stay aligned with exported APIs.

## `sources/bpf-next/drivers/iio/magnetometer/af8133j.c`
- Purpose: Voltafield AF8133J IIO magnetometer driver using regmap, runtime PM, optional reset GPIO, regulators, and triggered buffering.
- Important symbols/config: `af8133j_data`, range/scales, mount-matrix ext info, `af8133j_power_up/down/reset()`, `af8133j_take_measurement()`, `af8133j_read_measurement()`, runtime PM ops, OF/I2C IDs. Dependencies/integration: regmap over I2C, bulk regulators, GPIO reset, IIO triggered buffer, PM runtime autosuspend. Risks/study notes: unknown product IDs are tolerated to support fallback compatibles; `set_scale` temporarily disables runtime PM and defers hardware write if suspended.

## `sources/bpf-next/drivers/iio/magnetometer/ak8974.c`
- Purpose: shared IIO/regmap driver for AK8974, AMI305/306, and HSCDTD008A magnetometers with optional DRDY IRQ and runtime PM.
- Important symbols/config: large register/variant map, `ak8974` state, detection/selftest/calibration logging, forced-measurement flow (`trigmeas`/`await_drdy`/`getresult`), per-variant channel layouts/scales, regmap access policy callbacks. Dependencies/integration: I2C regmap, regulators, mount matrix, IIO triggered buffers, PM autosuspend, shared IRQ support. Risks/study notes: some scale values are explicitly “GUESSING” for undocumented variants; calibration data is logged/seeded into randomness but not applied to conversion.

## `sources/bpf-next/drivers/iio/magnetometer/ak8975.c`
- Purpose: IIO driver for the AK8975 family and register-compatible AK8963/AK0991x parts, including calibration ASA handling, optional EOC GPIO/IRQ, regulators, reset GPIO, and runtime PM.
- Important symbols/config: `ak_def_array` abstracts per-chip register layout/scaling; `ak8975_setup()` reads fuse ROM ASA and caches `raw_to_gauss`; `ak8975_start_read_axis()` supports interrupt/GPIO/polled completion; triggered buffer path reads all axes. Dependencies/integration: SMBus reads, GPIO/IRQ, regulators `vdd`/`vid`, mount matrix, IIO raw/scale ABI. Risks/study notes: unknown WIA2 IDs are allowed for compatible variants; buffer path does not read/check ST2 after the block read, unlike single-axis path.

## `sources/bpf-next/drivers/iio/magnetometer/als31300.c`
- Purpose: IIO driver for Allegro ALS31300 hall sensor with temperature plus 3-axis magnetic channels, runtime PM, and triggered buffer support.
- Important symbols/config: EEPROM/volatile register definitions, 12-bit axis extraction macros from split 32-bit registers, `als31300_variant_info` sensitivity, `als31300_get_measure()`, per-channel raw/scale/offset, I2C/I3C-agnostic regmap. Dependencies/integration: regmap, runtime PM autosuspend, regulator enable, IIO triggered buffer with timestamp storage. Risks/study notes: driver assumes default EEPROM/interrupt configuration and explicitly does not support EEPROM-configured events; magnetometer scale depends entirely on compatible-selected sensitivity because runtime detection is unavailable.

## `sources/bpf-next/drivers/iio/magnetometer/bmc150_magn.c`
- Purpose: shared Bosch BMC150/BMC156/BMM150 magnetometer core implementing compensation, oversampling/ODR control, triggered buffers, optional DRDY trigger, PM, and regulator handling.
- Important symbols/config: trim register struct and compensation formulas, presets/ODR tables, `bmc150_magn_read_xyz()`, `set_max_odr()` guard between oversampling and ODR, exported `regmap_config`, `probe/remove`, PM ops. Dependencies/integration: consumed by I2C/SPI frontends via exported namespace `IIO_BMC150_MAGN`; uses mount matrix, IIO ext info, runtime/system PM, trigger registration. Risks/study notes: compensation depends on trim register reads on each sample path; trigger and direct-read paths both rely on mutex serialization and PM state correctness.

## `sources/bpf-next/drivers/iio/magnetometer/bmc150_magn.h`
- Purpose: public header for BMC150 shared core.
- Important symbols/config: exports `bmc150_magn_regmap_config`, `bmc150_magn_pm_ops`, and common `probe/remove` entry points. Integration role: bus frontends include this to reuse the core. Risks/study notes: interface is intentionally small, so transport code cannot bypass core policy.

## `sources/bpf-next/drivers/iio/magnetometer/bmc150_magn_i2c.c`
- Purpose: thin I2C frontend for the BMC150 shared core.
- Important symbols/config: creates I2C regmap, passes `client->irq` and optional ID-derived name into `bmc150_magn_probe()`, and forwards remove. Dependencies/integration: depends entirely on `bmc150_magn.[ch]`, OF/I2C matching, shared PM ops. Risks/study notes: almost no device-specific logic here, so transport bugs mostly reduce to regmap init or wrong compatibles/IDs.

## `sources/bpf-next/drivers/iio/magnetometer/bmc150_magn_spi.c`
- Purpose: thin SPI frontend for the same BMC150 shared core.
- Important symbols/config: `devm_regmap_init_spi()`, SPI ID lookup, forwarding probe/remove to shared core. Dependencies/integration: shared core plus SPI regmap. Risks/study notes: no explicit SPI mode/speed setup here, so defaults must already suit the device/bus controller configuration.

## `sources/bpf-next/drivers/iio/magnetometer/hid-sensor-magn-3d.c`
- Purpose: HID Sensor Hub-backed IIO magnetometer/rotation driver that maps HID usages into dynamic IIO channels and streaming buffers.
- Important symbols/config: `magn_3d_state`, report-address tables, dynamic channel creation in `magn_3d_parse_report()`, raw reads via `sensor_hub_input_attr_get_raw_value()`, trigger/callback flow through `magn_3d_capture_sample()` and `magn_3d_proc_event()`. Dependencies/integration: HID sensor hub common helpers, IIO buffer/trigger, platform device IDs for HID usage `200083`. Risks/study notes: channel presence and bit widths depend entirely on HID report descriptors; `u32` storage is assumed as the maximum sample width.

## `sources/bpf-next/drivers/iio/magnetometer/hmc5843.h`
- Purpose: shared declarations for HMC5843/HMC5883/HMC5983 core and bus frontends.
- Important symbols/config: register constants, `enum hmc5843_ids`, `hmc5843_data` state including mount matrix and scan buffer, exported common probe/remove and PM ops. Integration role: common ABI between core and I2C/SPI shims. Risks/study notes: channel ordering differences are handled in core tables, not this header.

## `sources/bpf-next/drivers/iio/magnetometer/hmc5843_core.c`
- Purpose: common regmap/IIO implementation for HMC5843/HMC5883/HMC5883L/HMC5983, including continuous conversion, programmable gain/rate, measurement-configuration enum, and triggered buffering.
- Important symbols/config: variant tables for scales/sample rates/channels, `hmc5843_set_mode()/wait_measurement()/read_measurement()`, ext info enums `meas_conf`, sysfs availability attributes, common probe/remove and PM exports. Dependencies/integration: shared by both bus drivers via namespace `IIO_HMC5843`; uses mount matrix and triggered-buffer setup. Risks/study notes: probe validates only the `"H43"` ID triplet and relies on caller-selected variant ID for channel ordering/scales; no explicit runtime PM.

## `sources/bpf-next/drivers/iio/magnetometer/hmc5843_i2c.c`
- Purpose: I2C frontend for the HMC5843 core with constrained regmap access tables.
- Important symbols/config: readable/writable/volatile regmap tables, `devm_regmap_init_i2c()`, `hmc5843_common_probe()/remove()`, I2C/OF IDs carrying variant IDs. Dependencies/integration: shared core, sleep PM wrapper, regcache RBTREE. Risks/study notes: frontend only exposes registers up to `ID_END`, so any later extension needs regmap table changes here.

## `sources/bpf-next/drivers/iio/magnetometer/hmc5843_spi.c`
- Purpose: SPI frontend for HMC5983 using the same common core.
- Important symbols/config: SPI regmap tables, `read_flag_mask = 0xc0` for autoincrement reads, explicit `SPI_MODE_3` and `8MHz` setup, single supported SPI ID `hmc5983`. Dependencies/integration: shared core and PM ops. Risks/study notes: SPI path is intentionally limited to HMC5983, unlike the broader I2C variant set.

## `sources/bpf-next/drivers/iio/magnetometer/mag3110.c`
- Purpose: IIO I2C driver for Freescale MAG3110 with magnetometer and temperature channels, configurable sample rate, calibration bias registers, triggered buffer support, and simple suspend/resume.
- Important symbols/config: `mag3110_request()/read()`, sample-frequency table, standby/active reconfiguration helpers, per-channel raw/scale/calibbias ABI, regulators `vdd`/`vddio`. Dependencies/integration: SMBus block reads, mutex, IIO direct-mode claim/release, PM sleep ops. Risks/study notes: no IRQ/continuous-buffer event support despite TODO; sample-rate changes can force one-shot vs continuous behavior through `ctrl_reg1` and derived `sleep_val`.

## `sources/bpf-next/drivers/iio/magnetometer/mmc35240.c`
- Purpose: MEMSIC MMC35240 IIO driver using regmap, SET/RESET coil sequencing, OTP-based axis compensation, and programmable bandwidth-as-sample-frequency.
- Important symbols/config: resolution/props tables, OTP conversion macros, `mmc35240_hw_set()/init()/take_measurement()`, `raw_to_mgauss()` compensation, regmap caching and suspend/resume cache sync. Dependencies/integration: I2C regmap, mutex, simple PM sleep ops, IIO raw/scale/samp-freq ABI. Risks/study notes: no continuous mode/PM/runtime buffering per TODO; product ID is read and logged but not validated against a constant.

## `sources/bpf-next/drivers/iio/magnetometer/mmc5633.c`
- Purpose: MEMSIC MMC5633/MMC5603 driver supporting both I2C and I3C, including optional I3C HDR-DDR transfers for measurement/status/data reads.
- Important symbols/config: register map, `mmc5633_read_measurement()` dual-path (HDR or SDR/I2C), raw extraction from packed 20-bit XYZ data, temp scale/offset, `read_avail` for sample frequencies, shared `mmc5633_common_probe()`. Dependencies/integration: regmap over I2C/I3C, mutex for whole-measurement serialization, simple PM cache sync, `module_i3c_i2c_driver`. Risks/study notes: HDR path depends on controller/device capability probing; no triggered buffer or runtime PM; name/compatible mix covers both `mmc5603` and `mmc5633`.

## `sources/bpf-next/drivers/iio/magnetometer/rm3100-core.c`
- Purpose: shared RM3100 core for I2C/SPI with direct reads, continuous-measurement buffered mode, optional IRQ-backed DRDY handling, and programmable sample rate/cycle count.
- Important symbols/config: reg ranges/tables exported for bus regmaps, `rm3100_wait_measurement()`, `read_mag()`, sample-rate table with conversion times, `set_cycle_count()` scale coupling, buffer pre/post-enable using `CMM`, trigger handler repacking 24-bit samples into scan layout. Dependencies/integration: IIO buffers/triggers, regmap, completion+mutex, exported namespace `IIO_RM3100`. Risks/study notes: frequency changes while buffered require CMM restart; scale is tied to cycle count and implicitly adjusted when switching to/from 600 Hz.

## `sources/bpf-next/drivers/iio/magnetometer/rm3100-i2c.c`
- Purpose: I2C transport wrapper for RM3100 core.
- Important symbols/config: regmap config built from exported readable/writable/volatile tables, `rm3100_common_probe()` with `client->irq`, OF match only. Dependencies/integration: shared core and namespace import. Risks/study notes: no remove callback because the common path uses devm-managed registration/setup.

## `sources/bpf-next/drivers/iio/magnetometer/rm3100-spi.c`
- Purpose: SPI transport wrapper for RM3100 core.
- Important symbols/config: SPI regmap with `read_flag_mask = 0x80`, explicit `SPI_MODE_0` and `1MHz` limit, forwards `spi->irq` to common probe. Dependencies/integration: shared RM3100 core and OF match. Risks/study notes: transport enforces conservative bus settings because device max data rate is limited.

## `sources/bpf-next/drivers/iio/magnetometer/rm3100.h`
- Purpose: public header for RM3100 shared core.
- Important symbols/config: exported regmap access tables and `rm3100_common_probe()` prototype. Integration role: consumed by I2C/SPI frontends. Risks/study notes: no remove prototype because cleanup is devm-driven in the visible wrappers/core.
