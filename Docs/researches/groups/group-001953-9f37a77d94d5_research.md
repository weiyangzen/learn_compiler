## `sources/bpf-next/drivers/iio/light/bh1745.c`
- Purpose: IIO `i2c` driver for the ROHM BH1745 color sensor, exposing 4 intensity channels (`red/green/blue/clear`), shared gain/integration-time controls, threshold events, and triggered-buffer capture.
- Important symbols/config: register map around `BH1745_SYS_CTRL`/`MODE_CTRL1`/`MODE_CTRL2`/`INTR`; `bh1745_gain[]` and `bh1745_itimes[]` feed `iio_gts` helper logic; `BH1745_CHANNEL()` defines modified intensity channels with scan slots 0..3 plus timestamp.
- Dependencies/integration: built on `regmap`, `iio_gts-helper`, direct-mode raw reads, IIO events, triggered buffers, optional IRQ-backed event reporting, regulator `vdd`, and DT match `"rohm,bh1745"`.
- Risks/study notes: scale/time setters try to preserve effective scale by trading gain vs integration time, so `bh1745_set_scale()` and `bh1745_set_int_time()` are the key behavior centers; `bh1745_read_raw()` returns `0` instead of the real error if `bh1745_get_int_time()` fails; interrupt event encoding uses `int_src` directly in `IIO_UNMOD_EVENT_CODE()`, so review channel/event mapping carefully if debugging userspace event IDs.

## `sources/bpf-next/drivers/iio/light/bh1750.c`
- Purpose: IIO `i2c` driver for BH1710/BH1715/BH1721/BH1750/BH1751 ambient-light sensors, exporting one `IIO_LIGHT` channel with raw value, computed scale, and writable integration time.
- Important symbols/config: `bh1750_chip_info_tbl[]` captures per-chip `mtreg` bounds, time/scale conversion constants, listing stride, and bit masks; `bh1750_change_int_time()` programs the two-part MTreg value; `bh1750_read()` issues one-shot high-resolution measurement and sleeps for `mtreg_to_usec * mtreg`.
- Dependencies/integration: plain SMBus/I2C transactions, optional `reset` GPIO from firmware, `pm_sleep` suspend hook, `i2c_device_id`/OF matching, and a custom sysfs attribute for integration-time availability.
- Risks/study notes: integration time is the main tuning interface and scale is derived from `mtreg`; reset handling comment says “low-high” but the actual sequence is `1` then `0`, so polarity/intent should be double-checked against board wiring; registration is non-devm (`iio_device_register()`), so remove path is important.

## `sources/bpf-next/drivers/iio/light/bh1780.c`
- Purpose: IIO `i2c` driver for the BH1780 ambient-light sensor, exposing raw light data and fixed integration time, with runtime PM to keep the sensor powered only when useful.
- Important symbols/config: `BH1780_CMD_BIT` prefixes all register accesses; `bh1780_read_raw()` reads `BH1780_REG_DLOW` as a word; runtime suspend/resume toggles `BH1780_REG_CONTROL` between `BH1780_PON` and `BH1780_POFF`.
- Dependencies/integration: SMBus byte/word access, runtime PM autosuspend, `debugfs_reg_access`, simple direct-mode IIO registration, DT match `"rohm,bh1780gli"`.
- Risks/study notes: probe eagerly powers the device and then hands control to runtime PM; `pm_runtime_get_sync()` return values are ignored in read/remove paths, so PM failures may be masked; `debugfs_reg_access` is useful for low-level inspection when studying register behavior.

## `sources/bpf-next/drivers/iio/light/cm32181.c`
- Purpose: IIO `i2c` driver for Capella CM3218/CM32181/CM32182 ambient-light sensors, exposing processed lux, calibration scale, and integration time, with ACPI-specific setup support.
- Important symbols/config: `cm32181_reg_init()` identifies the chip and selects the correct integration-time tables; `conf_regs[]` caches programmable registers; ACPI `CPM0`/`CPM1` parsing can override initial register values, calibration scale, and lux-per-bit constants.
- Dependencies/integration: SMBus word I/O, optional ACPI object parsing, dummy-client creation for ARA/real-address split on some ACPI systems, simple suspend/resume hooks, and devm IIO registration.
- Risks/study notes: lux computation in `cm32181_get_lux()` depends on cached integration-time state plus firmware calibration data; `write_raw()` for `IIO_CHAN_INFO_CALIBSCALE` returns `val` instead of a normal `0`, which is unusual for IIO write handlers; many decisions are driven by cached `conf_regs[]`, so mismatches with hardware state after external resets would matter.

## `sources/bpf-next/drivers/iio/light/cm3232.c`
- Purpose: IIO `i2c` driver for the CM3232 ambient-light sensor, exporting processed lux, calibration scale, and selectable integration times.
- Important symbols/config: `cm3232_als_it_scales[]` maps six supported integration times to register bits; `cm3232_reg_init()` resets/disables, validates `CM3232_HW_ID`, then writes default command state; lux conversion uses `mlux_per_bit`, base integration time, and `calibscale`.
- Dependencies/integration: SMBus byte/word transactions, OF match `"capella,cm3232"`, simple PM suspend/resume hooks that rewrite `regs_cmd`, and one custom sysfs availability attribute.
- Risks/study notes: state is maintained entirely in cached `regs_cmd`/`regs_als` without explicit locking; if concurrency matters, `cm3232_write_als_it()` and suspend/resume are the places to inspect; this driver is simpler than `cm32181` and has no event/IRQ path.

## `sources/bpf-next/drivers/iio/light/cm3323.c`
- Purpose: IIO `i2c` driver for the CM3323 color sensor, exposing raw `red/green/blue/clear` intensity channels plus shared integration-time control.
- Important symbols/config: `CM3323_CMD_CONF` is the central config register; `cm3323_int_time[]` lists 40 ms to 1280 ms integration options; `CM3323_COLOR_CHANNEL()` builds four modified intensity channels.
- Dependencies/integration: SMBus word I/O, mutex-protected raw/config access, one constant sysfs availability attribute, `devm_add_action_or_reset()` to disable the sensor on teardown, OF match `"capella,cm3323"`.
- Risks/study notes: `cm3323_init()` writes the updated config but then stores `data->reg_conf = ret`, where `ret` is the SMBus write status, not the register value; that makes the cached configuration likely wrong after probe and can corrupt later integration-time logic; if behavior is odd, inspect `reg_conf` caching first.

## `sources/bpf-next/drivers/iio/light/cm3605.c`
- Purpose: platform driver for a legacy CM3605 combo ambient-light/proximity device, using an external ADC channel for ALS and an IRQ line plus LED trigger for proximity.
- Important symbols/config: `cm3605_get_lux()` linearly maps processed ADC millivolts from `aout` into lux using `als_max`, which is derived from the `capella,aset-resistance-ohms` property; proximity events toggle `dir` between rising/falling on each IRQ.
- Dependencies/integration: platform device, regulator `vdd`, GPIO `aset`, external IIO consumer channel `"aout"`, LED trigger framework, and IRQ delivery; DT match `"capella,cm3605"`.
- Risks/study notes: the driver declares proximity event specs but provides no IIO event config/value handlers, so userspace gets pushed IRQ events without configurable thresholds through IIO; ALS quality depends entirely on the external ADC path and the resistor property being correct.

## `sources/bpf-next/drivers/iio/light/cm36651.c`
- Purpose: IIO `i2c` driver for CM36651, exposing proximity plus four color-light channels, per-channel integration-time controls, and proximity threshold events via a dedicated IRQ/ARA path.
- Important symbols/config: the device is split across three I2C addresses/clients (`client`, `ps_client`, `ara_client`); `cm36651_setup_reg()` initializes both ALS and PS blocks; `cm36651_set_operation_mode()` gates raw reads vs proximity-event mode.
- Dependencies/integration: regulator `vled`, dummy I2C clients for PS and Alert Response Address, threaded IRQ, raw SMBus operations, and custom IIO event handlers for proximity threshold enable/value.
- Risks/study notes: light-channel `.address` fields are index values, but `cm36651_read_output()` uses them directly in `i2c_smbus_read_word_data(client, chan->address)`, which strongly suggests raw light reads hit low-numbered registers rather than explicit color data registers; `cm36651_write_int_time()` writes `CS_CONF3` using a shifted single-channel value and may clobber other channel settings; this file needs careful register-address validation before trusting color data.

## `sources/bpf-next/drivers/iio/light/cros_ec_light_prox.c`
- Purpose: ChromeOS EC-backed IIO wrapper for either one light sensor or one proximity sensor, presenting EC motion-sense data through standard IIO interfaces.
- Important symbols/config: `cros_ec_light_prox_state` embeds `cros_ec_sensors_core_state`; read/write paths special-case raw/prox, processed/light, `CALIBBIAS`, and `CALIBSCALE` while delegating common attributes to core helpers.
- Dependencies/integration: tightly coupled to `cros_ec_sensors_core`, EC host commands (`MOTIONSENSE_CMD_SENSOR_OFFSET`, `..._RANGE`), triggered-buffer capture helpers, and platform IDs `cros-ec-prox` / `cros-ec-light`.
- Risks/study notes: only a single data channel plus timestamp is exposed because the EC already merges sensor data; calibration scale is packed/unpacked as EC 16.16-ish range format; most behavior lives in the shared EC core, so this file is mainly an adaptation layer.

## `sources/bpf-next/drivers/iio/light/gp2ap002.c`
- Purpose: IIO `i2c` driver for Sharp GP2AP002A00F/GP2AP002S00F proximity sensors, with optional ambient-light support on the A00F variant through an external ADC current channel.
- Important symbols/config: custom `regmap_bus` mixes byte writes with word reads that discard the low byte; `gp2ap002_init()` sets LED resistance, hysteresis, cycle/clock mode, and enables IRQ output; proximity IRQs rewrite hysteresis between “far” and “close” thresholds from firmware properties.
- Dependencies/integration: regulators `vdd` and `vio`, runtime PM, threaded IRQ, optional IIO consumer channel `"alsout"` of type `IIO_CURRENT`, and DT properties `sharp,proximity-far-hysteresis` / `...close-hysteresis`.
- Risks/study notes: this driver exposes ALS raw reads and proximity event enable, but not a raw proximity data channel; runtime resume fully reinitializes the device, so property-driven hysteresis values are effectively part of hardware state; PM read path also ignores `pm_runtime_get_sync()` failure details.

## `sources/bpf-next/drivers/iio/light/gp2ap020a00f.c`
- Purpose: full-featured IIO `i2c` driver for Sharp GP2AP020A00F, supporting raw clear/IR/proximity reads, triggered buffers, ALS threshold events, and proximity rise/fall ROC events with strict mode arbitration.
- Important symbols/config: `opmode_regs_settings[]`, `gp2ap020a00f_set_operation_mode()`, and `gp2ap020a00f_exec_cmd()` are the central state machine; cached `thresh_val[]` plus `GP2AP020A00F_FLAG_LUX_MODE_HI` manage dynamic ALS range scaling; triggered buffer logic expands light samples from 16-bit registers to 24-bit-in-32-bit scan storage.
- Dependencies/integration: `regmap`, regulator `vled`, IIO triggered buffers, custom trigger allocation, waitqueue-based raw-conversion completion, `irq_work` to bridge IRQs into trigger polls, and manual IRQ handler swapping between threshold mode and proximity-detect mode.
- Risks/study notes: the feature matrix is intentionally constrained and enforced in software, especially “proximity events cannot coexist with triggers/ALS events”; `gp2ap020a00f_write_prox_event_config()` frees and re-requests the IRQ with a different handler, which is operationally delicate; if studying behavior, start with `exec_cmd()` and the two IRQ handlers.

## `sources/bpf-next/drivers/iio/light/hid-sensor-als.c`
- Purpose: HID sensor-hub IIO driver for ambient-light-class devices, mapping HID usages into intensity, illuminance, color temperature, and chromaticity channels with buffered capture.
- Important symbols/config: `als_usage_ids[]` defines report parsing order; `als_parse_report()` discovers which usages exist and builds channels dynamically; `als_capture_sample()` copies HID samples into `scan.illum[]`, duplicating `HID_USAGE_SENSOR_LIGHT_ILLUM` into both intensity and illuminance channels.
- Dependencies/integration: HID sensor hub callbacks, `hid_sensor_*` common attribute helpers, trigger setup from `hid-sensor-trigger.h`, dynamic scan masks, and platform IDs `HID-SENSOR-200041` / `HID-SENSOR-LISS-0041`.
- Risks/study notes: scale/offset/sampling/hysteresis are shared through common HID helpers rather than device-specific code; both “intensity” and “light” channels can represent the same HID illuminance field; raw sample capture uses direct casts from `raw_data`, so alignment/packing assumptions come from the HID sensor hub layer.

## `sources/bpf-next/drivers/iio/light/hid-sensor-prox.c`
- Purpose: HID sensor-hub IIO driver for human presence/proximity/attention sensors, exposing whichever HID usages are present as IIO channels with buffered output.
- Important symbols/config: `prox_usage_ids[]` enumerates presence, proximity, and attention; `prox_parse_report()` builds channels dynamically and stores per-channel scale metadata; attention values are multiplied by 100 in both direct reads and buffered capture.
- Dependencies/integration: same HID sensor common/trigger infrastructure as the ALS driver, dynamic scan masks, sensor-hub callbacks, and platform IDs `HID-SENSOR-200011` / `HID-SENSOR-LISS-0226`.
- Risks/study notes: the channel set is report-dependent and may be smaller than the static max; there is no timestamp channel in the scan layout, only the channel value array; like the ALS HID driver, raw-data casting assumes the hub-delivered buffer format is already suitable.

## `sources/bpf-next/drivers/iio/light/iqs621-als.c`
- Purpose: platform child driver for Azoteq IQS621/622 light/proximity functionality layered on top of the `iqs62x` MFD core, mainly translating core events into IIO events and exposing raw/proximity/light registers.
- Important symbols/config: `iqs621_als_private` caches event enable states and threshold bytes; `iqs621_als_init()` writes threshold registers and unmasks the relevant global event bits; `iqs621_als_notifier()` consumes core notifications and emits IIO events for light threshold, range changes, and IQS622 proximity.
- Dependencies/integration: requires the parent `iqs62x_core`, its `regmap`, device descriptor masks/register addresses, and blocking notifier chain; channels differ for IQS621 vs IQS622 based on `prod_num`.
- Risks/study notes: the read path is register-centric and the event path is notifier-centric, so correct core event delivery is essential; proximity threshold handling on IQS622 dynamically switches between “prox” and “touch” threshold registers based on the requested value range, which changes effective resolution and should be remembered during debugging.

## `sources/bpf-next/drivers/iio/light/isl29018.c`
- Purpose: IIO `i2c` driver for ISL29018/29023/29035, supporting ambient light, IR intensity, and on-chip proximity/IR-suppression measurements, with chip-specific channel sets.
- Important symbols/config: `isl29018_int_utimes[][]` and `isl29018_scales[][]` encode resolution/range combinations; `isl29018_chip_init()` follows the vendor brownout-recovery sequence and validates ISL29035 device ID; light readings use processed lux, while IR/proximity expose raw values.
- Dependencies/integration: `regmap`, regulator `vcc`, simple PM suspend/resume with re-init, ACPI/I2C/OF matching, and extra sysfs controls for available scales/times plus `proximity_on_chip_ambient_infrared_suppression`.
- Risks/study notes: light conversion math uses integer steps and loses some fractional precision while applying scale and calibration; the “ambient infrared suppression” sysfs knob only changes cached `prox_scheme` until the next proximity read programs it; if chip bring-up fails after brownout/power cycling, `isl29018_chip_init()` is the first place to inspect.

## `sources/bpf-next/drivers/iio/light/isl29028.c`
- Purpose: IIO `i2c` driver for ISL29028/29030 concurrent ambient-light and proximity sensors, exposing processed lux, raw IR, and raw proximity with runtime PM autosuspend.
- Important symbols/config: `isl29028_prox_data[]` maps supported sampling frequencies to hardware sleep-index values; `isl29028_set_als_ir_mode()` arbitrates ALS vs IR mode and enables conversions; `isl29028_clear_configure_reg()` is the common shutdown/reset path.
- Dependencies/integration: `regmap`, runtime PM, direct-mode IIO registration, custom availability sysfs attributes for proximity sampling frequency and ALS scale, OF/I2C matching.
- Risks/study notes: error paths in `isl29028_read_raw()` / `write_raw()` return early after `pm_runtime_resume_and_get()` and can skip the balancing `pm_runtime_put_autosuspend()`, which is a PM-reference leak risk; `IIO_CHAN_INFO_SAMP_FREQ` read returns `IIO_VAL_INT` while filling both `val` and `val2`, which looks inconsistent; ALS mode currently forces high-lux range in `isl29028_set_als_ir_mode(ISL29028_MODE_ALS)`, so the user-selected `lux_scale` is not fully honored during ALS reads.

## `sources/bpf-next/drivers/iio/light/isl29125.c`
- Purpose: IIO `i2c` driver for the ISL29125 RGB sensor, exposing raw green/red/blue channels, shared scale selection, and triggered-buffer capture.
- Important symbols/config: `isl29125_regs[]` maps scan index to measurement mode and data register; `isl29125_read_data()` temporarily switches the chip into per-color mode, waits for conversion, polls `ISL29125_STATUS_CONV`, then restores `conf1`; buffer enable switches the device into continuous `ISL29125_MODE_RGB`.
- Dependencies/integration: SMBus byte/word I/O, triggered-buffer framework, simple PM suspend/resume, and one constant `scale_available` sysfs attribute.
- Risks/study notes: direct raw reads and buffered operation use different acquisition models, so mixed usage should be studied carefully; the trigger handler reads RGB data registers directly without an explicit data-ready poll, relying on continuous RGB mode established in `buffer_postenable()`; there is no IRQ/event support beyond the generic triggered-buffer path.
