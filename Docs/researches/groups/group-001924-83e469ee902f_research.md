## `sources/bpf-next/drivers/iio/accel/sca3300.c`
- Purpose: SPI IIO driver for Murata `sca3300` and `scl3300` industrial accelerometers; exposes accel, temperature, and for `scl3300` inclination channels plus triggered-buffer capture.
- Important symbols: `struct sca3300_chip_info` is the per-chip capability table; `sca3300_chip_tbl[]` binds channel layouts, scan masks, scale/frequency tables, mode maps, chip IDs, and angle support. `sca3300_transfer()` implements the 4-byte request/response protocol with CRC8 and status decoding.
- Configuration/modeling: channel specs are macro-generated; operating mode controls both scale and filter frequency, so `sca3300_set_frequency()` searches for a mode preserving current accel scale. `sca3300_init()` performs SW reset, settle delay, WHOAMI detection, and enables angle output on `scl3300`.
- Dependencies/integration: built on SPI + IIO core + triggered buffer APIs; uses CRC8 helpers, unaligned BE16 accessors, `devm_iio_triggered_buffer_setup()`, OF/SPI ID tables, and debugfs reg access.
- Risks: mode coupling means writes to scale/frequency are not independent; error handling depends on the device returning `-EINVAL` semantics for status reads; per-channel triggered reads are potentially slow versus burst-capable hardware; CRC/status failures become generic I/O-style failures to userspace.
- Study notes: follow the flow `probe -> init -> chip selection -> channel table -> read_raw/write_raw`; the driver is table-driven, so adding variants mostly means extending `sca3300_chip_tbl[]` and related maps.

## `sources/bpf-next/drivers/iio/accel/ssp_accel_sensor.c`
- Purpose: thin Samsung sensorhub accelerometer frontend that exposes SSP accelerometer data as an IIO device.
- Important symbols: `ssp_accel_read_raw()` / `ssp_accel_write_raw()` only handle sampling frequency via shared SSP helpers; `ssp_process_accel_data()` delegates frame handling to `ssp_common_process_data()`.
- Configuration/modeling: fixed 3-axis scan layout via `ssp_acc_channels[]`; `ssp_accel_scan_mask[] = { 0x7, 0 }` enables XYZ; timestamp channel appended.
- Dependencies/integration: relies heavily on shared SSP infrastructure from `ssp_sensors.h` and `ssp_iio_sensor.h`; probe installs a kfifo buffer, registers the IIO device, then calls `ssp_register_consumer()` so the hub can feed it.
- Risks: parent device lookup is brittle (`indio_dev->dev.parent->parent`); there is no device-local data path logic here, so correctness depends on shared SSP contracts and buffer formatting.
- Study notes: this file is mostly glue; real semantics live in the shared SSP common layer and hub transport.

## `sources/bpf-next/drivers/iio/accel/st_accel.h`
- Purpose: shared header for ST accelerometer drivers, mainly device-name constants and buffer-trigger API declarations.
- Important symbols: the long list of `*_ACCEL_DEV_NAME` strings is the canonical identity space used across OF/ACPI/I2C/SPI matching and settings lookup; `st_accel_allocate_ring()` and `st_accel_trig_set_state()` are optional buffer hooks.
- Configuration/modeling: `CONFIG_IIO_BUFFER` gates whether buffer support is real or compiled to no-op stubs; `ST_ACCEL_TRIGGER_SET_STATE` abstracts that conditionality for trigger ops.
- Dependencies/integration: consumed by core, transport, and buffer source files; depends on `st_sensors.h` types.
- Risks: the device-name list is ABI-like within this subsystem because settings lookup and match tables depend on exact string identity.
- Study notes: treat this as the shared namespace and feature-switch header for the ST accelerometer family.

## `sources/bpf-next/drivers/iio/accel/st_accel_buffer.c`
- Purpose: triggered-buffer support for ST accelerometers using the common ST sensor helper layer.
- Important symbols: `st_accel_trig_set_state()` toggles data-ready IRQs; `st_accel_buffer_postenable()` limits enabled axes to the active scan mask before powering the sensor; `st_accel_allocate_ring()` wires `st_sensors_trigger_handler`.
- Configuration/modeling: post-enable narrows enabled axes, pre-disable restores `ST_SENSORS_ENABLE_ALL_AXIS` after disabling the sensor.
- Dependencies/integration: all hardware work is delegated to `st_sensors_set_dataready_irq()`, `st_sensors_set_axis_enable()`, `st_sensors_set_enable()`, and common triggered-buffer setup.
- Risks: assumes `active_scan_mask[0]` fully represents enabled axes; failure path restores all axes, which is safe but broad.
- Study notes: small but important bridge between generic IIO buffering and ST shared sensor control logic.

## `sources/bpf-next/drivers/iio/accel/st_accel_core.c`
- Purpose: main shared implementation for a large family of ST-compatible accelerometers; defines channel formats, chip settings tables, sysfs attributes, ACPI orientation handling, and common probe flow.
- Important symbols: `st_accel_sensors_settings[]` is the core database, mapping WAI IDs and device names to channel width, ODR tables, full-scale tables, BDU, IRQ routing, SIM bit, boot time, and bus quirks. `st_accel_common_probe()` is the central bring-up path used by I2C/SPI frontends.
- Configuration/modeling: provides 8/12/16-bit channel templates with mount-matrix ext info; exposes `sampling_frequency_available` and `in_accel_scale_available`; raw/scale/frequency operations route through shared ST helper functions.
- Dependencies/integration: deeply coupled to `linux/iio/common/st_sensors.h`; optionally integrates ACPI `_ONT` orientation data via `apply_acpi_orientation()`, otherwise falls back to generic `iio_read_mount_matrix()`. Trigger allocation is conditional on `CONFIG_IIO_TRIGGER` and IRQ presence.
- Risks: this file is table-heavy and correctness depends on register constants being exact per variant; ACPI `_ONT` translation includes a vendor-specific remap matrix that is non-obvious; defaulting current fullscale/ODR to first table entries may matter for power/perf expectations.
- Study notes: the settings table is the real heart of the driver family. To understand a specific ST part, locate its entry here first, then follow `st_accel_common_probe()` into the common ST helper layer.

## `sources/bpf-next/drivers/iio/accel/st_accel_i2c.c`
- Purpose: I2C transport wrapper for the shared ST accelerometer core.
- Important symbols: `st_accel_of_match[]`, `st_accel_acpi_match[]`, and `st_accel_id_table[]` map firmware/bus identifiers to the device-name strings consumed by `st_accel_get_settings()`. `st_accel_i2c_probe()` performs the transport-specific setup.
- Configuration/modeling: device names may be normalized by `st_sensors_dev_name_probe()` before settings lookup; probe allocates `struct st_sensor_data`, stores chosen settings, configures the bus, enables power, then calls `st_accel_common_probe()`.
- Dependencies/integration: depends on `st_sensors_i2c_configure()`, `st_sensors_power_enable()`, and the shared core exported symbols.
- Risks: name resolution is a hard dependency; if firmware/bus IDs drift from the settings table, probe fails early with `-ENODEV`.
- Study notes: almost no sensor logic lives here; it is a pure identity-and-bus adapter for the shared core.

## `sources/bpf-next/drivers/iio/accel/st_accel_spi.c`
- Purpose: SPI transport wrapper for the shared ST accelerometer core.
- Important symbols: `st_accel_of_match[]` and `st_accel_id_table[]` provide SPI/DT matching; `st_accel_spi_probe()` mirrors the I2C probe path with SPI-specific configuration.
- Configuration/modeling: `spi->modalias` is normalized through `st_sensors_dev_name_probe()`, then matched into `st_accel_get_settings()`.
- Dependencies/integration: uses `st_sensors_spi_configure()`, shared `st_sensor_data`, and `st_accel_common_probe()`.
- Risks: same settings-string coupling as the I2C frontend; the file intentionally supports only the SPI-capable subset of the larger settings table.
- Study notes: compare with `st_accel_i2c.c`; the transport wrappers are intentionally symmetric and minimal.

## `sources/bpf-next/drivers/iio/accel/stk8312.c`
- Purpose: I2C IIO driver for the Sensortek STK8312 8-bit 3-axis accelerometer, supporting direct reads, configurable scale/sample rate, IRQ-triggered buffering, and suspend/resume.
- Important symbols: `struct stk8312_data` caches mode/range/sample-rate and owns the trigger state; `stk8312_otp_init()` runs a vendor OTP sequence required before active mode; `stk8312_set_mode()`, `stk8312_set_range()`, and `stk8312_set_sample_rate()` all force standby before register edits.
- Configuration/modeling: scale table represents `+/-6g` and `+/-16g`; sample-rate table covers `3.125` to `400 Hz`; channels are 8-bit signed accel plus soft timestamp; sysfs availability strings are constant attrs.
- Dependencies/integration: uses SMBus byte/block ops, optional IRQ-backed IIO trigger, `iio_triggered_buffer_setup()`, and manual non-devm register/unregister paths for trigger/buffer/device.
- Risks: active-mode transitions rerun OTP init and add latency; direct raw reads power the device on/off around each sample; cleanup paths are manual and more error-prone than newer `devm_` style; buffered partial-channel reads store raw bytes in scan order without per-channel metadata.
- Study notes: this driver is stateful and mode-sensitive; the OTP sequence is the part to remember because it constrains when register operations are safe.

## `sources/bpf-next/drivers/iio/accel/stk8ba50.c`
- Purpose: I2C IIO driver for the Sensortek STK8BA50 10-bit accelerometer with direct reads, scale/sample-rate control, IRQ-triggered buffers, and PM hooks.
- Important symbols: `stk8ba50_scale_table[]` maps register values to micro-scale outputs; `stk8ba50_samp_freq_table[]` maps bandwidth register values to sample rates; `stk8ba50_set_power()` toggles suspend/normal through `POWMODE`.
- Configuration/modeling: channels are 10-bit signed accel values stored in 16-bit words with `shift = 6`; default range is `+/-2g`, default sample rate is `1792 Hz`; interrupts are enabled/mapped during probe before optional trigger registration.
- Dependencies/integration: SMBus byte/word/block reads, IIO trigger/buffer core, optional IRQ polling trigger, and ACPI/I2C ID matching.
- Risks: the `STK8BA50_ACCEL_CHANNEL` macro looks malformed for `info_mask_shared_by_type` because the second `BIT(...)` line is not ORed inside the field initializer; if this mirrors upstream exactly, it is a code-quality red flag worth verifying. There is also a typo in `scan.timetamp`, harmless but indicative. Power transitions are not mutex-protected in all paths.
- Study notes: this driver is structurally similar to `stk8312.c`, but uses 16-bit word reads and shifted 10-bit data; compare the buffered fast path and trigger setup between the two.

## `sources/bpf-next/drivers/iio/adc/88pm886-gpadc.c`
- Purpose: GPADC IIO driver for the Marvell 88PM886 PMIC, exposing voltage, resistance, and internal temperature channels with runtime PM.
- Important symbols: `pm886_gpadc_channels[]` encodes channel type and per-channel LSB scaling in `address`; `gpadc_get_raw()` reads 12-bit big-endian samples; `gpadc_get_resistance_ohm()` enables GPADC biasing, searches for a usable bias current, and computes resistance from `uV/uA`.
- Configuration/modeling: voltage channels return raw + scale; temperature adds offset using `ABSOLUTE_ZERO_MILLICELSIUS`; GPADC0-3 are modeled as resistance channels using processed reads only; runtime PM powers the ADC block around reads and autosuspends after 50 ms.
- Dependencies/integration: depends on the `88pm886` MFD, dummy I2C device for the GPADC register page, regmap, IIO direct mode, and runtime PM.
- Risks: resistance measurement relies on heuristic voltage windows and warnings rather than a hardware status bit; `gpadc_set_bias()` uses `regmap_assign_bits()`, so correctness depends on that API’s semantics; cleanup after failures in resistance-path bias search is handled, but the final bias-disable ignores its own return value.
- Study notes: the key modeling trick is overloading `chan->address` as LSB size, which is later reused for both scale reporting and processed conversions.

## `sources/bpf-next/drivers/iio/adc/Kconfig`
- Purpose: top-level Kconfig menu for IIO ADC drivers.
- Important symbols/configuration: adds `config 88PM886_GPADC` with `depends on MFD_88PM886_PMIC`, `default MFD_88PM886_PMIC`, and module name `88pm886-gpadc`; also contains the broader ADC-driver inventory and shared helper configs such as `IIO_ADC_HELPER` and `AD_SIGMA_DELTA`.
- Dependencies/integration: this is the build-time entry point that makes `88pm886-gpadc.c`, `ab8500-gpadc.c`, `ad4000.c`, and peers selectable; corresponding `select` lines pull in IIO buffering, regmap, SPI offload, etc.
- Risks: ordering is explicitly required to stay alphabetical; help text and defaults form user-visible kernel config ABI. Mis-specified `depends on` / `select` relationships here can break otherwise-correct drivers.
- Study notes: for this work item, the `88PM886_GPADC` entry is the new/locally relevant hook tying the driver into the build.

## `sources/bpf-next/drivers/iio/adc/Makefile`
- Purpose: object build map for IIO ADC drivers.
- Important symbols/configuration: `obj-$(CONFIG_88PM886_GPADC) += 88pm886-gpadc.o` ties the Marvell driver to its Kconfig symbol; the file also shows composite objects such as `xilinx-xadc-y := ...`.
- Dependencies/integration: this is the final build-system glue after Kconfig symbol selection.
- Risks: like Kconfig, ordering is expected to stay alphabetical; missing or mismatched object names will silently orphan a configured driver from the build.
- Study notes: use this file to confirm module/object naming when tracing from Kconfig symbol to compiled artifact.

## `sources/bpf-next/drivers/iio/adc/ab8500-gpadc.c`
- Purpose: complex GPADC driver for the ST-Ericsson AB8500 family, exposing direct/raw and processed conversions for multiple PMIC-internal and external measurement channels, with runtime-PM-managed regulator power and interrupt-driven conversion completion.
- Important symbols: `struct ab8500_gpadc_chan_info` models per-channel ADC mode, averaging, trigger edge, and timer; `ab8500_gpadc_read()` programs the conversion, waits on `completion`, and reads single or double results; `ab8500_gpadc_read_calibration_data()` parses OTP calibration words into gain/offset tables.
- Configuration/modeling: channels are discovered from firmware child nodes, not statically compiled; processed values are returned in millivolts/milliamps/millicelsius depending on channel type. Some channels support hardware-triggered conversions, and combined channels can yield secondary `ibat` data.
- Dependencies/integration: relies on the ABX500/AB8500 MFD register APIs, interrupt names from the platform device, a `vddadc` regulator, runtime PM, and IIO `fwnode_xlate` for consumer references.
- Risks: large amount of device-family-specific calibration math and OTP bit unpacking makes maintenance error-prone; conversion code has many ASIC-version branches and special cases; some fallback behavior uses interpolation when calibration is unavailable, changing precision; `pm_runtime_get_sync()` return value is not checked.
- Study notes: understand this file in three layers: firmware channel parsing, conversion sequencing, and OTP-based processed-value calibration. The OTP decoding comments are essential documentation.

## `sources/bpf-next/drivers/iio/adc/ad4000.c`
- Purpose: SPI IIO driver for the Analog Devices AD4000/AD402x/AD768x/AD769x/AD79xx family, supporting single-shot reads, triggered buffers, and optionally SPI-offloaded DMA streaming.
- Important symbols: `struct ad4000_chip_info` is the central per-chip descriptor holding channel layout, timing spec, hardware-gain support, and max sample rate; `ad4000_prepare_*_message()` builds optimized SPI message patterns for 3-wire, 4-wire, and offload modes; `ad4000_fill_scale_tbl()` precomputes available scale entries, including span-compression variants.
- Configuration/modeling: chip variants differ by signedness, bit width, reg-access capability, timing (`t_conv_ns`, `t_quiet2_ns`), and max rate. `adi,sdi-pin` selects wiring mode (`sdi`/`high`/`cs`/`low`), `adi,high-z-input` toggles config register bits, `adi,gain-milli` quantizes external hardware gain for ADAQ parts, and SPI offload adds writable `sampling_frequency`.
- Dependencies/integration: uses SPI core, regulator bulk enable, optional CNV GPIO, SPI offload trigger/DMA APIs, IIO triggered buffers or DMAengine buffers, and OF/SPI match tables.
- Risks: behavior depends heavily on physical wiring mode; some combinations are explicitly unsupported (`sdi-pin=cs` with offload, `sdi-pin=low` entirely). Single-shot and buffer timing correctness relies on carefully constructed SPI message delays and controller behavior such as `SPI_MOSI_IDLE_HIGH`. Scale reporting is derived, not queried from hardware, so gain/reference assumptions must be correct.
- Study notes: this is a highly parameterized family driver. Start with `ad4000_probe()` branch selection (`offload` + `sdi-pin`), then inspect the chosen message-preparation path and associated IIO channel spec.
