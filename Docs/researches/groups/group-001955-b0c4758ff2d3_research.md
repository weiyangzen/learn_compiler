## `sources/bpf-next/drivers/iio/light/rohm-bu27034.c`
- Purpose: IIO driver for the ROHM BU27034 ambient light sensor, exposing one processed `IIO_LIGHT` channel (`mlux`) plus two raw 16-bit intensity channels; optional software-buffered capture is implemented because the chip has no data-ready interrupt.
- Important symbols/config: `struct bu27034_data`, `bu27034_gains[]`, `bu27034_itimes[]`, `bu27034_fixp_calc_lx()`, `bu27034_buffer_thread()`; regmap ranges explicitly mark data and status registers volatile/read-only; scale/time handling is delegated to the IIO GTS helper namespace.
- Dependencies/integration/risks: depends on `regmap`, `regulator`, `iio_gts`, `kfifo`; probe wires an I2C device with OF match `rohm,bu27034anuc`; notable risks are the polling-based buffer timing fragility called out in comments, direct-read error paths in `bu27034_get_mlux()` that can leave measurement enabled, and a suspicious `return 0` on gain-read failure inside `bu27034_try_set_int_time()`.

## `sources/bpf-next/drivers/iio/light/rpr0521.c`
- Purpose: ROHM RPR-0521 ALS/proximity IIO driver; it exposes proximity plus two ALS raw channels (`DATA0`, `DATA1`) and supports triggered buffered reads, but lux/illuminance synthesis is explicitly still `TODO`.
- Important symbols/config: `struct rpr0521_data`, `rpr0521_gain[]`, `rpr0521_samp_freq_i[]`, `rpr0521_set_power_state()`, and the trigger path `rpr0521_drdy_irq_*()` plus `rpr0521_trigger_consumer_handler()`; gain tables are surfaced via constant sysfs attrs and writable sample-frequency options are intentionally limited to `0`, `2.5`, and `10` Hz.
- Dependencies/integration/risks: built on `regmap`, runtime PM, IIO triggered buffers, and optional IRQ-backed trigger producer/consumer plumbing; probe supports ACPI/I2C IDs; risk areas are the fairly intricate PM bookkeeping flags (`*_ps_need_en`, `*_need_dis`), silent narrowing of writable sample-rate modes versus the full table, and resume code that calls `regcache_sync()` without checking its return.

## `sources/bpf-next/drivers/iio/light/si1133.c`
- Purpose: Silabs SI1133 combined ambient-light/UV driver with processed lux output plus raw white/IR/UV channel reads; raw measurements use a force-convert command path while lux uses three dedicated ADC channel configurations and a polynomial from Silicon Labs’ reference code.
- Important symbols/config: `struct si1133_data`, `si1133_command()`, `si1133_param_set/query()`, `si1133_init_lux_channels()`, `si1133_get_lux()`, and the coefficient tables `lux_coeff`/`si1133_int_time_table`; channel 0 is reused dynamically for exposed raw reads while ADCs 1-3 are reserved for lux.
- Dependencies/integration/risks: depends on `regmap`, completion/IRQ synchronization, unaligned big-endian 24-bit reads, and IIO direct mode; probe hard-requires an IRQ and fails otherwise; study points are the command/response sequence handling, shared mutable ADC0 state for all exported raw channels, and the fact that integration time / scale / hardwaregain are effectively global despite multiple logical channels.

## `sources/bpf-next/drivers/iio/light/si1145.c`
- Purpose: Multi-variant driver for SI1132 and SI1141/2/3/5/6/7 sensors, covering visible/IR light, UV, proximity, temperature, voltage, and LED current controls, with both direct reads and triggered-buffer/autonomous sampling support.
- Important symbols/config: `struct si1145_data`, `si1145_command()`, `si1145_param_set/query()`, `si1145_set_chlist()`, `si1145_trigger_set_state()`, variant channel tables (`si1132_channels`, `si1141_channels`, etc.), and `si1145_part_info[]`; sampling frequency is stored as compressed or uncompressed `MEAS_RATE` depending on part.
- Dependencies/integration/risks: uses SMBus transactions rather than regmap, IIO triggers/buffers, and variant selection via I2C ID `driver_data`; notable constraints are the single-AUX-channel scan-mask validator, the command-counter recovery path (`rsp_seq < 0` forces reset), and buffer packing logic that depends on contiguous active channels and part-specific channel layouts.

## `sources/bpf-next/drivers/iio/light/st_uvis25.h`
- Purpose: Shared interface/header for the ST UVIS25 UV sensor core and bus wrappers.
- Important symbols/config: defines `ST_UVIS25_DEV_NAME`, `struct st_uvis25_hw` (`regmap`, `trig`, `enabled`, `irq`), exports `st_uvis25_probe()` and `st_uvis25_pm_ops`.
- Dependencies/integration/risks: acts as the ABI between `st_uvis25_core.c` and the I2C/SPI frontends; minimal logic here, but the shared `enabled` flag is important because suspend/resume behavior in the core depends on it.

## `sources/bpf-next/drivers/iio/light/st_uvis25_core.c`
- Purpose: Core UVIS25 implementation providing a single processed UV index channel, optional triggered buffer support, suspend/resume hooks, and exported reusable probe logic for both I2C and SPI wrappers.
- Important symbols/config: `st_uvis25_check_whoami()`, `st_uvis25_set_enable()`, `st_uvis25_read_oneshot()`, `st_uvis25_allocate_trigger()`, `st_uvis25_allocate_buffer()`, and `st_uvis25_init_sensor()`; one-shot reads enable the sensor, wait `1500 ms`, then disable before reading to avoid IRQ races.
- Dependencies/integration/risks: depends on `regmap`, IIO triggered buffers/triggers, and IRQ polarity detection via `irq_get_trigger_type()`; notable risks are the long synchronous sleep in direct reads, manual IRQ masking around one-shot access, and the fact that only an 8-bit processed sample is surfaced.

## `sources/bpf-next/drivers/iio/light/st_uvis25_i2c.c`
- Purpose: Thin I2C transport wrapper for the UVIS25 core.
- Important symbols/config: `st_uvis25_i2c_regmap_config` sets 8-bit regs/vals and uses `UVIS25_I2C_AUTO_INCREMENT` for both read/write flag masks; probe just builds a regmap then delegates to `st_uvis25_probe()`.
- Dependencies/integration/risks: integrates the core with OF compatible `st,uvis25`, I2C IDs, and shared PM ops namespace; low-risk wrapper, with bus behavior concentrated in the regmap flag configuration.

## `sources/bpf-next/drivers/iio/light/st_uvis25_spi.c`
- Purpose: Thin SPI transport wrapper for the UVIS25 core.
- Important symbols/config: `st_uvis25_spi_regmap_config` uses SPI-specific read and auto-increment flags (`UVIS25_SENSORS_SPI_READ`, `UVIS25_SPI_AUTO_INCREMENT`); probe mirrors the I2C wrapper by creating a regmap and calling `st_uvis25_probe()`.
- Dependencies/integration/risks: integrates the common core with SPI IDs and OF match `st,uvis25`; main study point is the bus-specific command bit layout rather than any additional sensor logic.

## `sources/bpf-next/drivers/iio/light/stk3310.c`
- Purpose: Sensortek STK3013/STK3310/STK3311/STK3335 ambient-light and proximity driver with direct reads plus proximity threshold events.
- Important symbols/config: `struct stk3310_data`, regmap-field definitions such as `stk3310_reg_field_als_gain`, `stk3310_reg_field_ps_it`, event handlers `stk3310_irq_*()`, and scale/integration tables `stk3310_scale_table` / `stk3310_it_table`; `proximity-near-level` is read from firmware properties and exposed as custom ext info.
- Dependencies/integration/risks: built on `regmap_field`, IIO events, and optional threaded IRQs with OF/ACPI/I2C matching; a notable behavior is that unknown chip IDs only log and do not abort probe, and there is no explicit runtime PM or buffer path, so state/power handling is comparatively simple but always-on after init.

## `sources/bpf-next/drivers/iio/light/tcs3414.c`
- Purpose: TAOS TCS3414-family color sensor driver exposing raw green/red/blue/clear 16-bit channels, configurable gain/integration time, and triggered buffered reads.
- Important symbols/config: `struct tcs3414_data`, `tcs3414_req_data()`, `tcs3414_trigger_handler()`, `tcs3414_scales[][]`, and `tcs3414_times[]`; probe powers the chip, sets free-running 12 ms timing, caches gain/control state, and installs a triggered buffer.
- Dependencies/integration/risks: uses raw SMBus accesses, simple PM suspend/resume, and no explicit event/IRQ logic despite a TODO mentioning missing interrupt/threshold/prescaler support; there is no locking around mutable cached register fields, so concurrent sysfs writes versus reads/buffer enablement are a study point.

## `sources/bpf-next/drivers/iio/light/tcs3472.c`
- Purpose: TAOS TCS3472-family color light sensor driver with raw RGBC channels, programmable gain/integration time, threshold events on the clear channel, and triggered-buffer capture.
- Important symbols/config: `struct tcs3472_data`, `tcs3472_req_data()`, `tcs3472_events[]`, `tcs3472_intr_pers[]`, `tcs3472_event_handler()`, and `tcs3472_show_int_time_available()`; integration time is effectively any `(256 - ATIME) * 2400 us` value representable by one byte.
- Dependencies/integration/risks: direct SMBus I/O with optional shared falling-edge IRQ, manual `iio_triggered_buffer_setup()`/cleanup instead of devm, and PM powerdown/resume helpers; key risks are manual resource unwinding, clear-channel-only event semantics, and period configuration that rounds to the first matching persistence bucket rather than preserving an exact user request.

## `sources/bpf-next/drivers/iio/light/tsl2563.c`
- Purpose: Classic TSL256x ambient light driver exposing processed lux plus raw broadband/IR channels, with threshold interrupts and per-channel calibration factors.
- Important symbols/config: `struct tsl2563_chip`, auto-ranging table `tsl2563_gainlevel_table[]`, `tsl2563_get_adc()`, `tsl2563_adc_to_lux()`, `tsl2563_calib_adc()`, delayed power-off work, and event support via threshold registers; ADC values are normalized to a “400 ms, 16x gain” space before lux conversion.
- Dependencies/integration/risks: depends on SMBus, IIO events, delayed work, and OF/I2C matching; notable complexity is the interplay between delayed power-off, suspend state, IRQ-enabled mode, and automatic gain shifting, plus pointer-based gainlevel stepping without explicit bounds checks in `tsl2563_adjust_gainlevel()`.

## `sources/bpf-next/drivers/iio/light/tsl2583.c`
- Purpose: TSL2580/81/83 ambient light driver with raw channel0/channel1 access, processed lux, runtime PM, calibration bias/scale controls, and a writable lux-segment table via sysfs.
- Important symbols/config: `struct tsl2583_chip`, `struct tsl2583_settings`, `tsl2583_get_lux()`, `tsl2583_als_calibrate()`, `tsl2583_set_als_time()`, and the default ratio table `tsl2583_default_lux[]`; integration time is constrained to 50 ms multiples and gain is an index into `gainadj[]`.
- Dependencies/integration/risks: built on SMBus and runtime PM, but no buffered/event path; a notable design quirk is that lux reads rely on a status/interrupt-valid bit and then clear it manually even though the driver “does not support interrupts”, and the writable lux table parser is powerful but error-prone because it trusts a flat comma-separated integer payload.

## `sources/bpf-next/drivers/iio/light/tsl2591.c`
- Purpose: TSL2591 high-sensitivity ALS driver exposing raw IR/full-spectrum channels, processed lux, configurable gain/integration time, and threshold/persistence-based events with runtime PM.
- Important symbols/config: `struct tsl2591_chip`, `struct tsl2591_als_settings`, `tsl2591_read_channel_data()`, `tsl2591_set_als_gain_int_time()`, threshold setters, persist conversion helpers, and defaults such as `TSL2591_DEFAULT_ALS_INT_TIME` / `_GAIN`; lux is computed from channel 0/1 counts using a CPL formula and gain multipliers `{1,25,428,9876}`.
- Dependencies/integration/risks: uses SMBus, runtime PM autosuspend, optional IRQ event handling, and no buffered path; risks include missing zero-check for `als_ch0` before `((als_ch1 * 1000) / als_ch0)`, `write_raw()` performing hardware writes without an explicit runtime-PM resume, and event enabling mostly toggling the PM reference while actual interrupt-enable bits are applied through resume/power-state paths rather than directly in `write_event_config()`.
