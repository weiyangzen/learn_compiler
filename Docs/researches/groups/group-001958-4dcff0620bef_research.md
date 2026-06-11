## `sources/bpf-next/drivers/iio/magnetometer/si7210.c`
- Purpose/integration: I2C IIO driver for the Silicon Labs Si7210 Hall-effect sensor, exposing one `IIO_MAGN` channel with raw/scale/offset and one `IIO_TEMP` channel with processed temperature. Probe wires up `regmap`, a `vdd` regulator, device init, and direct-mode registration.
- Key symbols/config: `si7210_data` caches OTP-derived temperature coefficients and two scale tables (`scale_20_a[]`, `scale_200_a[]`); `si7210_regmap_conf` tightly constrains readable/writeable/volatile registers; `si7210_fetch_measurement()` serializes single-shot reads with `fetch_lock`, selects `DSPSIGSEL`, kicks `ONEBURST`, then bulk-reads `DSPSIGM/L`; `si7210_set_scale()` rewrites A0-A5 calibration registers from OTP snapshots.
- Risks/study notes: temperature math is the subtle part: it uses OTP gain/offset, supply voltage compensation, and a quadratic formula, but `temp *= (1 + (data->temp_gain / 2048));` integer-truncates the gain term to zero for all `s8` values, so the gain correction appears ineffective. Wakeup uses a read-byte fallback because the preferred empty-write wakeup is not expressible via current APIs; study OTP sequencing and `ARAUTOINC` enable if debugging misreads.

## `sources/bpf-next/drivers/iio/magnetometer/st_magn.h`
- Purpose/integration: shared header for ST magnetometer transport/core files, mainly defining supported device-name strings and the buffer/trigger interface used by the common core.
- Key symbols/config: device-name macros (`LIS3MDL_MAGN_DEV_NAME`, `IIS2MDC_MAGN_DEV_NAME`, etc.); conditional `CONFIG_IIO_BUFFER` API exposing `st_magn_allocate_ring()` and `st_magn_trig_set_state()`, with `ST_MAGN_TRIGGER_SET_STATE` collapsing to `NULL` when buffering is disabled.
- Risks/study notes: small but important ABI glue layer; if adding a new ST magnetometer variant, this header is where the canonical name used across OF/I2C/SPI/core must stay aligned.

## `sources/bpf-next/drivers/iio/magnetometer/st_magn_buffer.c`
- Purpose/integration: triggered-buffer support for the ST common magnetometer stack. It is the buffer-side companion to `st_magn_core.c`.
- Key symbols/config: `st_magn_trig_set_state()` delegates DRDY IRQ enable/disable to `st_sensors_set_dataready_irq()`, `st_magn_buffer_postenable()`/`predisable()` gate sensor power via `st_sensors_set_enable()`, and `st_magn_allocate_ring()` installs a triggered buffer using generic `st_sensors_trigger_handler`.
- Risks/study notes: intentionally thin wrapper over `st_sensors`; behavior depends heavily on common-library semantics, so debugging buffer issues usually means reading `drivers/iio/common/st_sensors*` alongside this file.

## `sources/bpf-next/drivers/iio/magnetometer/st_magn_core.c`
- Purpose/integration: common ST magnetometer core shared by I2C and SPI frontends. It defines channel layouts, the per-chip register/ODR/fullscale tables, raw read/write handlers, trigger wiring, and the common probe path.
- Key symbols/config: `st_magn_sensors_settings[]` is the heart of the driver, mapping WAI IDs and device names to register layouts, endian/layout variants (`st_magn_16bit_channels`, `_2_`, `_3_`, `_4_`), ODR tables, full-scale gain tables, BDU/DRDY/SPI-sim settings, and boot times. `st_magn_read_raw()` delegates raw access to `st_sensors_read_info_raw()` and reports scale from `current_fullscale`, including separate `gain2` for Z on older parts.
- Risks/study notes: this file is data-driven; most new-device work is table maintenance, not logic. The main risk is mismatching a chip to the wrong channel layout or endianness variant, which would silently corrupt axis data; mount-matrix handling is also centralized here.

## `sources/bpf-next/drivers/iio/magnetometer/st_magn_i2c.c`
- Purpose/integration: I2C transport frontend for the ST magnetometer core. It resolves device naming from OF/I2C IDs, configures bus access through `st_sensors_i2c_configure()`, powers the part, then calls `st_magn_common_probe()`.
- Key symbols/config: `st_magn_of_match[]` maps compatible strings to the shared name constants; `st_magn_i2c_probe()` uses `st_sensors_dev_name_probe()` to normalize the runtime name and `st_magn_get_settings()` from the core to select the settings block.
- Risks/study notes: nearly all behavior is inherited from the core and `st_sensors_i2c`; breakage here is typically name/compatible mismatch or transport configuration failure rather than measurement logic.

## `sources/bpf-next/drivers/iio/magnetometer/st_magn_spi.c`
- Purpose/integration: SPI transport frontend for the same ST core, analogous to the I2C file but using `st_sensors_spi_configure()`.
- Key symbols/config: `st_magn_of_match[]` intentionally preserves legacy `-magn` compatibles for some devices; `st_magn_spi_probe()` normalizes `spi->modalias`, resolves settings through `st_magn_get_settings()`, enables power, and hands off to `st_magn_common_probe()`.
- Risks/study notes: compatible-string policy is part of the file’s contract, especially for single-chip vs multi-chip devices. As with I2C, functional bugs are more likely to be in shared-core data or common ST SPI helpers than here.

## `sources/bpf-next/drivers/iio/magnetometer/tlv493d.c`
- Purpose/integration: I2C IIO driver for the Infineon TLV493D 3D magnetic sensor with direct reads, triggered-buffer capture, and runtime PM. Exposes X/Y/Z magnetic channels plus temperature.
- Key symbols/config: direct-stream I2C access is central here: the sensor only supports read/write streams from register 0, so the driver maintains a 4-byte write shadow `wr_regs[]`; `tlv493d_set_operating_mode()` edits packed mode bits; `tlv493d_get_measurements()` runtime-resumes the device, polls until `TEMP_CHANNEL` indicates valid data, decodes 12-bit axis/temp samples, and services both sysfs reads and the trigger handler.
- Risks/study notes: study the sensor’s odd bus protocol first; it explains why there is no regmap. Poll timing is derived from `tlv493d_sample_rate_us[]`, so mode changes directly affect timeout behavior. The driver defaults to master-controlled mode, which minimizes power by measuring on demand; if later exposing mode selection, powerdown paths and polling assumptions need re-checking.

## `sources/bpf-next/drivers/iio/magnetometer/tmag5273.c`
- Purpose/integration: I2C/regmap IIO driver for TI’s TMAG5273, exposing temperature, X/Y/Z magnetic axes, angle, and magnitude with configurable oversampling and range plus runtime PM autosuspend.
- Key symbols/config: `tmag5273_data` tracks device version, current averaging, scale range, and angle mode; `tmag5273_scale[][]` is version-dependent magnetic resolution data; `tmag5273_get_measure()` serializes multi-register reads, waits for `TMAG5273_CONV_STATUS_COMPLETE`, then bulk-reads T/X/Y/Z, angle, and magnitude; `tmag5273_chip_init()` programs 32x averaging, continuous mode, XYZ enable, angle selection, and temperature enable.
- Risks/study notes: the driver intentionally registers even for unknown manufacturer IDs or reserved versions, only warning, so fallback DT compatibles can bind questionable hardware. `tmag5273_wake_up()` ignores the return value of its dummy `regmap_read()`, so wake failures may surface later. Angle scaling is reported in radians via a fractional constant, which is easy to misread if tracing raw vs processed user ABI.

## `sources/bpf-next/drivers/iio/magnetometer/yamaha-yas530.c`
- Purpose/integration: large multi-variant I2C IIO driver for Yamaha YAS53x magnetometers (`yas530`, `yas532`, `yas533`, `yas537`), with per-chip calibration extraction, compensation formulas, triggered buffering, optional reset GPIO, regulators, and runtime PM.
- Key symbols/config: `yas5xx_chip_info_tbl[]` is the main polymorphic table, selecting chip ID, scaling, temperature reference, calibration readers, measurement functions, offset calibration, and power-on flow. `yas530_get_calibration_data()`, `yas532_get_calibration_data()`, and `yas537_get_calibration_data()` unpack dense OTP bitfields into `yas5xx_calibration`; `yas530_get_measure()` and `yas537_get_measure()` convert raw sensor-specific formats into temperature and XYZ outputs.
- Risks/study notes: this is calibration-heavy code with many undocumented vendor formulas, so the main risk is subtle arithmetic/bitfield mistakes rather than bus plumbing. Runtime PM read paths use `pm_runtime_get_sync()`/`put_autosuspend()` without explicit negative-return handling before measurement. For study, start with the chip-info table, then the calibration extraction functions, then the measurement/linearization pipeline.

## `sources/bpf-next/drivers/iio/multiplexer/Kconfig`
- Purpose/integration: Kconfig entry for the generic IIO multiplexer driver.
- Key symbols/config: `config IIO_MUX` builds the `iio-mux` module and selects the generic `MULTIPLEXER` framework.
- Risks/study notes: no runtime logic here; the important integration fact is the dependency on the mux subsystem, not on a specific sensor class.

## `sources/bpf-next/drivers/iio/multiplexer/Makefile`
- Purpose/integration: build glue for the multiplexer directory.
- Key symbols/config: `obj-$(CONFIG_IIO_MUX) += iio-mux.o` is the only object emitted.
- Risks/study notes: alphabetical-order comment suggests maintainers expect this file to stay mechanically tidy as more mux drivers are added.

## `sources/bpf-next/drivers/iio/multiplexer/iio-mux.c`
- Purpose/integration: platform IIO “fan-out” driver that presents multiple synthetic child channels by switching a hardware mux and forwarding reads/writes to a single parent IIO channel.
- Key symbols/config: `struct mux` stores the `mux_control`, parent `iio_channel`, generated `iio_chan_spec`s, per-child ext-info caches, and optional settle delay. `mux_probe()` reads a `channels` string array from firmware, allocates one child per non-empty label, clones parent `ext_info` handlers, and registers a new direct-mode IIO device. `iio_mux_select()` performs the mux switch and replays cached ext-info state when moving between children.
- Risks/study notes: ext-info caching is the tricky ABI piece; child-local writable attributes are preserved in software and replayed onto the parent each time a path is selected. This means out-of-band changes to the real parent channel can desynchronize cached child state. The driver assumes `parent->channel` is the representative template for all forwarded accesses.

## `sources/bpf-next/drivers/iio/orientation/Kconfig`
- Purpose/integration: Kconfig menu for HID-backed orientation/inclinometer IIO drivers.
- Key symbols/config: `HID_SENSOR_INCLINOMETER_3D` and `HID_SENSOR_DEVICE_ROTATION` both depend on `HID_SENSOR_HUB` and select common HID/IIO trigger and buffer helpers.
- Risks/study notes: the select list shows these drivers are tightly coupled to the HID sensor hub stack rather than standalone sensor buses.

## `sources/bpf-next/drivers/iio/orientation/Makefile`
- Purpose/integration: build glue for the orientation directory.
- Key symbols/config: emits `hid-sensor-incl-3d.o` and `hid-sensor-rotation.o` under their respective Kconfig symbols.
- Risks/study notes: no special logic beyond straightforward symbol-to-object mapping.

## `sources/bpf-next/drivers/iio/orientation/hid-sensor-incl-3d.c`
- Purpose/integration: HID sensor-hub IIO driver for a 3-axis inclinometer, exposing X/Y/Z tilt channels with raw data, scale/offset, sampling frequency, hysteresis, and buffered capture through the HID trigger helper.
- Key symbols/config: `incl_3d_state` combines HID callback state, common HID sensor attributes, per-axis attribute descriptors, and buffered scan storage. `incl_3d_parse_report()` discovers report IDs/sizes for the three tilt usages and adjusts channel realbits dynamically; `incl_3d_capture_sample()` and `incl_3d_proc_event()` collect HID samples and push them into IIO buffers.
- Risks/study notes: raw sample extraction uses direct casts from `raw_data` to `u32`/`s64`, so it relies on the HID hub delivering aligned/native-endian payloads as expected by this stack. Because channel bit widths are report-derived, descriptor mismatches can surface as ABI-sized data issues rather than probe failures.

## `sources/bpf-next/drivers/iio/orientation/hid-sensor-rotation.c`
- Purpose/integration: HID sensor-hub IIO driver for quaternion-based device/relative/geomagnetic rotation sensors, exposing one `IIO_ROT` quaternion channel and timestamped buffered samples.
- Key symbols/config: `dev_rot_state` stores one HID quaternion descriptor and a scan buffer containing four quaternion elements plus two timestamps; `dev_rot_read_raw()` uses `read_raw_multi` to return four-component raw data; `dev_rot_proc_event()` intentionally duplicates the timestamp in two locations to preserve userspace compatibility with an older broken ABI layout.
- Risks/study notes: the ABI-compat duplicate timestamp is the standout design point and should not be removed casually. `dev_rot_capture_sample()` uses a heuristic on `raw_len` to distinguish 16-bit from larger quaternion payloads; that logic is compact but brittle if future HID descriptors encode quaternions differently.

## `sources/bpf-next/drivers/iio/position/Kconfig`
- Purpose/integration: Kconfig menu for linear/angular position sensors in this subset.
- Key symbols/config: `IQS624_POS` builds the Azoteq angle driver and depends on the `MFD_IQS62X` core or `COMPILE_TEST`; `HID_SENSOR_CUSTOM_INTEL_HINGE` enables the Intel custom HID hinge-angle driver and selects buffer/trigger HID helpers.
- Risks/study notes: the two entries represent very different stacks: one is an MFD child, the other a HID hub client.

## `sources/bpf-next/drivers/iio/position/Makefile`
- Purpose/integration: build glue for the position directory.
- Key symbols/config: emits `hid-sensor-custom-intel-hinge.o` and `iqs624-pos.o`.
- Risks/study notes: simple symbol/object mapping only.

## `sources/bpf-next/drivers/iio/position/hid-sensor-custom-intel-hinge.c`
- Purpose/integration: HID sensor-hub IIO driver for Intel’s custom hinge sensor, exporting three angular channels labeled hinge/screen/keyboard plus timestamped buffered data.
- Key symbols/config: `hinge_state` tracks three HID field descriptors, common HID attributes, per-channel labels, and scan storage; `hinge_parse_report()` discovers each custom-value field and adjusts channel `realbits`; `hinge_read_label()` exposes stable per-channel labels to userspace.
- Risks/study notes: like the other HID drivers, it depends on descriptor-derived widths and direct casts from HID payloads to `u32`/`int64_t`. The label path is part of the observable ABI, so channel ordering and naming are significant for userspace.

## `sources/bpf-next/drivers/iio/position/iqs624-pos.c`
- Purpose/integration: platform IIO child driver for Azoteq IQS624/625 angular position devices, layered on the `iqs62x` MFD core and its notifier chain. It provides raw angle reads, angle scaling, and change events.
- Key symbols/config: `iqs624_pos_private` stores parent-core linkage, event-notifier state, a mutex, and the last angle/event-enable state. `iqs624_pos_angle_en()` programs different event masks for IQS624 vs IQS625; `iqs624_pos_notifier()` handles parent reset reinitialization and pushes `IIO_EV_TYPE_CHANGE` when the angle changes; `iqs624_pos_angle_get()` reads either degree output or interval output depending on product.
- Risks/study notes: event behavior differs materially between IQS624 and IQS625, so prod-num detection is not cosmetic. Since event re-enable after reset depends on the notifier path, debugging missed events should include parent-core reset handling, not just local sysfs state.

## `sources/bpf-next/drivers/iio/potentiometer/Kconfig`
- Purpose/integration: Kconfig menu enumerating many IIO digital potentiometer drivers across I2C and SPI.
- Key symbols/config: one symbol per vendor family (`AD5110`, `MCP4531`, `TPL0102`, `X9250`, etc.), with bus dependencies and occasional helper selects such as `REGMAP_I2C` for `TPL0102`.
- Risks/study notes: useful as a map of supported parts; there is no shared library here, so each entry generally corresponds to a self-contained driver.

## `sources/bpf-next/drivers/iio/potentiometer/Makefile`
- Purpose/integration: build glue for all digital potentiometer drivers in this directory.
- Key symbols/config: maps each Kconfig symbol to its object (`ad5110.o`, `mcp4131.o`, `x9250.o`, etc.).
- Risks/study notes: purely mechanical, but the alphabetical-order note matters for maintenance consistency.

## `sources/bpf-next/drivers/iio/potentiometer/ad5110.c`
- Purpose/integration: I2C IIO driver for ADI AD5110/AD5112/AD5114 single-wiper digital potentiometers, exposing wiper raw value, computed resistance scale/offset, enable/shutdown, and an EEPROM-store sysfs attribute.
- Key symbols/config: `ad5110_cfg[]` captures variant resolution (`max_pos`, `shift`) and resistance; `ad5110_read()`/`write()` use DMA-safe 2-byte transfers; `ad5110_resistor_tol()` reads EEPROM tolerance and folds it into scale calculations; `store_eeprom` triggers RDAC-to-EEPROM persistence with a fixed 20 ms sleep.
- Risks/study notes: resistance reporting includes both nominal resistance and EEPROM-derived tolerance, so user-visible scale is per-device rather than purely variant-based. Probe relies on `i2c_get_match_data(client)` for config selection, so matching tables are part of functional setup, not just modalias decoration.

## `sources/bpf-next/drivers/iio/potentiometer/ad5272.c`
- Purpose/integration: I2C IIO driver for AD5272/AD5274 single-wiper digital potentiometers, exposing raw wiper position and scale.
- Key symbols/config: `ad5272_cfg[]` covers 10-bit vs 8-bit devices via `shift`; `ad5272_reset()` supports either an optional reset GPIO or the chip reset command; probe enables RDAC writes by writing `AD5272_CTL` with `AD5272_RDAC_WR_EN`.
- Risks/study notes: no value caching, so reads/writes reflect bus transactions directly. The reset flow is worth studying because it changes behavior depending on platform wiring.

## `sources/bpf-next/drivers/iio/potentiometer/ds1803.c`
- Purpose/integration: I2C IIO driver covering Maxim DS1803 dual-wiper parts and DS3502 single-wiper parts under one implementation.
- Key symbols/config: `ds1803_cfg[]` switches channel layouts, available raw range, nominal resistance, and read method; DS1803 uses bulk receive for both wipers, while DS3502 uses SMBus byte-data reads. `read_avail` exposes raw-position ranges as IIO ranges.
- Risks/study notes: the shared driver hides materially different bus protocols behind the config table, so variant selection is critical. DS1803 reads all channel values in one transaction and indexes into the result, which is efficient but assumes the device returns wipers in fixed order.

## `sources/bpf-next/drivers/iio/potentiometer/max5432.c`
- Purpose/integration: minimal I2C IIO driver for MAX5432-MAX5435, exposing a single output resistance channel with writeable wiper position and read-only scale.
- Key symbols/config: scale comes from OF match data (`MAX5432_OHM_50K` or `_100K`); raw writes encode the wiper into bits D7-D3 of the volatile register command `MAX5432_CMD_VREG`.
- Risks/study notes: there is no readback path for the raw wiper position, only scale. The driver uses `unsigned long ohm` and guards against overflow when exporting as `int`.

## `sources/bpf-next/drivers/iio/potentiometer/max5481.c`
- Purpose/integration: SPI IIO driver for MAX5481-MAX5484, exposing one resistance output with raw writes and scale, plus nonvolatile restore/save behavior.
- Key symbols/config: `max5481_write_cmd()` handles three SPI command formats: write wiper, copy AB to NV, and copy NV to AB; probe restores the wiper from NV, and a devm action saves it back on driver teardown.
- Risks/study notes: there is no raw readback, so runtime state is write-only from userspace. The teardown save is automatic and side-effectful, which matters if transient wiper changes should not persist.

## `sources/bpf-next/drivers/iio/potentiometer/max5487.c`
- Purpose/integration: SPI IIO driver for MAX5487/MAX5488/MAX5489 dual potentiometers, exposing two output channels with raw writes and resistance scale.
- Key symbols/config: channel addresses are prebuilt 16-bit commands (`MAX5487_WRITE_WIPER_A/B`); probe restores both wipers from NV, and remove explicitly saves both back to NV.
- Risks/study notes: unlike many newer drivers, registration and cleanup are non-devm (`iio_device_register()` / unregister in remove), so lifecycle is more manual. The variant’s resistance value is sourced from SPI/ACPI ID tables rather than OF.

## `sources/bpf-next/drivers/iio/potentiometer/mcp4018.c`
- Purpose/integration: I2C IIO driver for Microchip MCP4017/4018/4019 single-wiper devices, exporting raw position and scale.
- Key symbols/config: extremely small implementation: SMBus byte read for raw position, SMBus byte write for updates, variant resistance from match data, fixed max wiper position `127`.
- Risks/study notes: probe explicitly checks `I2C_FUNC_SMBUS_BYTE`; there is no fallback for plain I2C adapters. All three part numbers share identical logic here, differing only in matched resistance.

## `sources/bpf-next/drivers/iio/potentiometer/mcp41010.c`
- Purpose/integration: SPI IIO driver for Microchip MCP41xxx/MCP42xxx families, exposing one or two raw wiper outputs and scale.
- Key symbols/config: `mcp41010_cfg[]` determines number of wipers and nominal resistance; `mcp41010_data` caches last written values because the driver has no hardware readback path; `mcp41010_write_raw()` serializes SPI writes with a mutex and updates the software cache on success.
- Risks/study notes: raw reads are cache reads, not hardware reads, so values are only trustworthy if this driver is the sole writer and the device powers up in a known state. That cache-vs-hardware distinction is the key study point.

## `sources/bpf-next/drivers/iio/potentiometer/mcp4131.c`
- Purpose/integration: SPI IIO driver for a large Microchip MCP413x/414x/415x/416x/423x/424x/425x/426x family, supporting one or two wipers and both 129-step and 257-step parts.
- Key symbols/config: `mcp4131_cfg[]` captures wiper count, max position, and resistance; `mcp4131_read_raw()` uses a full-duplex SPI transfer and decodes protocol quirks via `MCP4131_CMDERR()` and `MCP4131_RAW()`; writes pack the address and upper data bit into the command byte.
- Risks/study notes: the `CMDERR` macro is counterintuitive: the code treats `!MCP4131_CMDERR(...)` as failure, so understanding the device protocol bit meaning is important before modifying it. This driver is the richer SPI counterpart to the simpler cache-only `mcp41010` implementation.

## `sources/bpf-next/drivers/iio/potentiometer/mcp4531.c`
- Purpose/integration: I2C/SMBus IIO driver for many MCP45xx/MCP46xx parts, exposing one or two raw wiper outputs, scale, and raw availability ranges.
- Key symbols/config: `mcp4531_cfg[]` encodes wiper count, raw range, and resistance; reads use `i2c_smbus_read_word_swapped()` with command/address packed into the SMBus command byte; writes similarly pack the upper data bit into the command.
- Risks/study notes: probe requires `I2C_FUNC_SMBUS_WORD_DATA`; if a platform lacks word transactions this driver will not bind. Variant explosion is handled entirely by tables, so correctness depends on those mappings being exhaustive and consistent.

## `sources/bpf-next/drivers/iio/potentiometer/tpl0102.c`
- Purpose/integration: regmap-backed I2C IIO driver for TI TPL0102/TPL0401 and ON CAT5140 digital potentiometers, exposing raw wiper position, scale, and raw availability.
- Key symbols/config: `tpl0102_cfg[]` covers one- vs two-wiper parts and differing max values; `tpl0102_regmap_config` is plain 8-bit/8-bit; raw reads/writes are direct `regmap_read()`/`write()` to channel-numbered registers.
- Risks/study notes: scale uses `avail[2] + 1` as the divisor, unlike some other drivers that divide by the max code directly; that reflects this device family’s step interpretation and is easy to compare incorrectly against sibling drivers.

## `sources/bpf-next/drivers/iio/potentiometer/x9250.c`
- Purpose/integration: SPI IIO driver for the Renesas X9250 quad potentiometer, exposing four output channels with raw read/write and scale.
- Key symbols/config: custom two/three-byte SPI command framing via `x9250_read8()`/`write8()`; probe enables three regulators (`vcc`, `avp`, `avn`), waits for power-up timing, and optionally acquires a write-protect GPIO that is toggled around writes.
- Risks/study notes: write protect is handled in software by forcing `wp` low before write and high afterward; if GPIO wiring is absent, writes still proceed because the line is optional. Module description says “ALSA SoC driver”, which appears stale relative to the actual IIO role.

## `sources/bpf-next/drivers/iio/potentiostat/Kconfig`
- Purpose/integration: Kconfig menu for digital potentiostats in this subset.
- Key symbols/config: only `LMP91000` is defined, depending on I2C and selecting regmap/IIO buffering helpers.
- Risks/study notes: this file mainly shows that the potentiostat category currently contains a single driver.

## `sources/bpf-next/drivers/iio/potentiostat/Makefile`
- Purpose/integration: build glue for the potentiostat directory.
- Key symbols/config: `obj-$(CONFIG_LMP91000) += lmp91000.o`.
- Risks/study notes: no logic beyond symbol/object mapping.
