## `sources/bpf-next/drivers/hwmon/ltc2947-core.c`
- Purpose: shared hwmon core for LTC2947 power/energy monitor. It implements register paging, raw register I/O via `regmap`, unit conversions, threshold/history reset logic, PM suspend/resume, and hwmon channel registration.
- Important symbols: `struct ltc2947_data` stores `regmap`, device pointer, computed `lsb_energy`, and GPIO-output capability. `ltc2947_val_read()` / `ltc2947_val_write()` are the central paged accessors for 16/24/48-bit values with sign extension. `ltc2947_setup()` programs defaults, optional external clock handling, accumulator/GPIO properties, and continuous mode.
- Configuration/dependencies: depends on `regmap`, hwmon core, optional clock input, and firmware properties such as `adi,accumulator-ctl-pol`, `adi,accumulation-deadband-microamp`, `adi,gpio-out-pol`, and `adi,gpio-in-accum`. Page 0 vs page 1 matters for live data vs thresholds.
- Integration role: exported `ltc2947_core_probe()`, `ltc2947_pm_ops`, and `ltc2947_of_match` are consumed by bus front-ends. Hwmon exposure is rich: voltage, current, power, temperature, fan-threshold temperature, and 64-bit energy.
- Risks: shared page register means concurrent accesses rely on regmap serialization; wrong page assumptions would corrupt readings/writes. Unit conversions are hand-coded and easy to regress. Alarm reads intentionally bulk-read a contiguous status block because the datasheet requires it; changing that would break alarm semantics. There is a likely typo/comment mismatch in energy scaling comments (`10E9` wording) and a visible bug in `hwmon_temp_max/min` writes using `val - 550` while reads use `+5500`, which looks suspicious and worth validating against datasheet/math.
- Study notes: the core is mostly a translation layer from datasheet encodings to hwmon ABI. Trace sensor paths through `ltc2947_read_*`, then compare with `ltc2947_write_*` and visibility helpers to understand what userspace can actually manipulate.

## `sources/bpf-next/drivers/hwmon/ltc2947-i2c.c`
- Purpose: thin I2C transport wrapper for the LTC2947 core.
- Important symbols: `ltc2947_regmap_config` uses 8-bit register and value widths; `ltc2947_probe()` creates an I2C regmap then calls `ltc2947_core_probe(map, i2c->name)`.
- Dependencies: Linux I2C and regmap subsystems, plus exported symbols from `ltc2947.h`.
- Integration role: binds compatible/name `ltc2947`, provides OF match table and PM hooks from the shared core.
- Risks: almost no local logic; failures are mainly regmap-init or missing ID/OF data.
- Study notes: compare with the SPI front-end to see how the same core is reused across buses.

## `sources/bpf-next/drivers/hwmon/ltc2947-spi.c`
- Purpose: SPI transport wrapper for the LTC2947 core.
- Important symbols: `ltc2947_regmap_config` uses 16-bit register words, 8-bit values, and `read_flag_mask = BIT(0)`; `ltc2947_probe()` initializes SPI regmap and delegates to `ltc2947_core_probe()`.
- Dependencies: SPI/regmap plus shared `ltc2947.h`.
- Integration role: bus-specific probe/ID plumbing while reusing all hwmon logic from the core.
- Risks: SPI register framing differs from I2C; any device-specific SPI protocol mismatch would surface here, not in the core.
- Study notes: the main thing to understand is the regmap configuration difference versus I2C.

## `sources/bpf-next/drivers/hwmon/ltc2947.h`
- Purpose: shared interface between the LTC2947 core and its bus drivers.
- Important symbols: forward declaration of `struct regmap`; externs for `ltc2947_of_match`, `ltc2947_pm_ops`, and `ltc2947_core_probe()`.
- Dependencies: intentionally minimal header surface.
- Integration role: keeps I2C/SPI wrappers decoupled from core internals.
- Risks: any ABI change here affects both front-ends.
- Study notes: this header defines the only cross-file contract for the LTC2947 driver family.

## `sources/bpf-next/drivers/hwmon/ltc2990.c`
- Purpose: I2C hwmon driver for LTC2990 power monitor with mode-dependent voltage/current/temperature channels.
- Important symbols: mode bit masks and lookup tables `ltc2990_attrs_ena_0[]` / `ltc2990_attrs_ena_1[]` determine which sysfs attributes are exposed. `ltc2990_get_value()` performs per-channel register selection and scaling.
- Configuration/dependencies: reads measurement mode either from firmware property `lltc,meas-mode` or from hardware `LTC2990_CONTROL`, then writes control register to continuous mode and triggers acquisition.
- Integration role: older-style sysfs-group hwmon driver, not the newer `hwmon_ops` model.
- Risks: visibility is computed from mode masks, so incorrect mode configuration silently changes ABI. Scaling uses fixed-point arithmetic and sign extension per signal type.
- Study notes: the intersection `ltc2990_attrs_ena_0[mode0] & ltc2990_attrs_ena_1[mode1]` is the key to understanding which channels appear.

## `sources/bpf-next/drivers/hwmon/ltc2991.c`
- Purpose: hwmon driver for LTC2991 exposing voltage, current, and temperature channels with per-pair configuration from firmware.
- Important symbols: `struct ltc2991_state` holds `regmap`, shunt values, and per-pair temperature enable flags. `ltc2991_init()` parses child fwnodes (`reg`, `shunt-resistor-micro-ohms`, `adi,temperature-enable`) and programs pair control registers.
- Configuration/dependencies: depends on a `vcc` regulator being enabled and on child-node firmware descriptions for sense resistor and temperature mode. Uses regmap + hwmon info API.
- Integration role: maps flexible device pair modes into runtime-visible hwmon channels; visibility is driven by `temp_en[]` and `r_sense_uohm[]`.
- Risks: current calculation divides by `r_sense_uohm[channel]`; visibility protects against zero shunts, but bad firmware still changes ABI. Channel numbering is nontrivial: `in0` is VCC, other voltages are offset by one.
- Study notes: read `ltc2991_is_visible()` carefully; it encodes the effective sensor matrix more clearly than the registration table.

## `sources/bpf-next/drivers/hwmon/ltc2992.c`
- Purpose: hwmon + GPIO driver for LTC2992 dual power monitor. It exposes two primary monitored rails plus four GPIO-based ADC channels, with writable thresholds and resettable history.
- Important symbols: `struct ltc2992_state` combines hwmon state, regmap, GPIO chip, mutex, and shunt resistors. `ltc2992_gpio_addr_map[]` centralizes per-GPIO data/alarm/control register mapping. Conversion helpers `ltc2992_get_voltage/current/power()` and setters mirror the device encoding widths.
- Configuration/dependencies: parses child nodes with `reg` and `shunt-resistor-micro-ohms`. Registers a Linux GPIO controller via `devm_gpiochip_add_data()`. Uses regmap for 1/2/3-byte transactions.
- Integration role: more than hwmon; it bridges sensor channels and GPIO control/status under one device.
- Risks: GPIO semantics are subtle. `ltc2992_gpio_set_multiple()` appears to write direction-control bits from the mask only and ignores requested output values in `bits`, so bulk-set behavior may be incomplete/incorrect. Alarm reads clear bits after reading, so read ordering matters. Threshold setters clamp to nonnegative ranges only.
- Study notes: separate the primary rail channels (`channel <= 1`) from GPIO-backed voltage channels (`channel > 1`). The address macros with `+ 0x32` encode the duplicated bank layout.

## `sources/bpf-next/drivers/hwmon/ltc4151.c`
- Purpose: simple SMBus hwmon driver for LTC4151 current/voltage monitor.
- Important symbols: `ltc4151_update_device()` caches six raw registers at ~6 Hz; `ltc4151_get_value()` reconstructs 12-bit ADC values and converts VIN, ADIN, and current using the configured shunt resistor.
- Configuration/dependencies: optional DT property `shunt-resistor-micro-ohms`, defaulting to `1000`. Uses legacy sysfs attribute groups rather than `hwmon_ops`.
- Integration role: exports `in1_input`, `in2_input`, and `curr1_input`.
- Risks: current scaling depends entirely on shunt accuracy. Cache freshness is time-based only; no explicit error recovery beyond returning failures.
- Study notes: this is a straightforward example of older hwmon style with a manual register cache.

## `sources/bpf-next/drivers/hwmon/ltc4215.c`
- Purpose: hwmon driver for LTC4215 hot-swap controller, exposing sense current, input/output voltage, derived power, and basic alarms.
- Important symbols: `ltc4215_update_device()` caches all seven registers at 10 Hz. `ltc4215_get_voltage()`, `ltc4215_get_current()`, and `ltc4215_power_show()` implement fixed-point conversions.
- Dependencies: plain SMBus byte operations and legacy sysfs attribute groups.
- Integration role: mostly a monitoring veneer over a hot-swap controller rather than a configurable policy engine.
- Risks: uses a hard-coded 4 mΩ sense resistor in current calculation; there is no firmware-configurable override. Read failures during cache updates are silently turned into zeroed registers, which can hide bus problems.
- Study notes: alarm bits come from `STATUS`, not a latched/clear-on-read fault log, so behavior differs from some later Linear parts.

## `sources/bpf-next/drivers/hwmon/ltc4222.c`
- Purpose: dual-channel hot-swap hwmon driver using regmap.
- Important symbols: `ltc4222_get_value()` bulk-reads 10-bit ADC words and converts ADIN, SOURCE, and SENSE. `ltc4222_bool_show()` reads fault registers and clears reported bits via `regmap_update_bits(..., 0)`.
- Dependencies: regmap over I2C; legacy sysfs attribute groups.
- Integration role: exposes two independent channels of voltage/current plus alarm status for undervoltage, overvoltage, overcurrent, and power/FET faults.
- Risks: current is always scaled for a 1 mΩ sense resistor and documented for userspace adjustment, so kernel-reported current is only nominal. Fault clearing on read changes stateful behavior for polling userspace.
- Study notes: `in1/in3` are source voltages, `in2/in4` are ADIN pins; the numbering is channel-paired, not signal-type grouped.

## `sources/bpf-next/drivers/hwmon/ltc4245.c`
- Purpose: hwmon driver for LTC4245 multi-rail hot-swap controller with optional extra GPIO ADC sampling.
- Important symbols: `ltc4245_update_gpios()` implements a round-robin GPIO ADC sampling scheme when `use_extra_gpios` is enabled. `ltc4245_in_regs[]` / `ltc4245_curr_regs[]` map hwmon channels to chip registers.
- Configuration/dependencies: optional platform data or OF boolean `ltc4245,use-extra-gpios`. Uses direct SMBus byte reads and new-style `hwmon_ops`.
- Integration role: exposes 8 primary voltage channels, 4 current/power channels, plus up to 3 extra GPIO analog inputs as `in9..in11`.
- Risks: no locking around cache updates despite comment references to `update_lock`; the struct does not actually contain one. GPIO analog values can return stale `-EAGAIN` after inactivity. Current scaling is hard-coded to board-specific resistor assumptions per rail.
- Study notes: channel numbering is offset in `ltc4245_read()`: hwmon `channel` is decremented before `ltc4245_read_in()`.

## `sources/bpf-next/drivers/hwmon/ltc4260.c`
- Purpose: regmap-based hwmon driver for LTC4260 positive-voltage hot-swap controller.
- Important symbols: `ltc4260_get_value()` converts single-byte registers to mV/mA. `ltc4260_bool_show()` reads and clears FAULT bits on demand.
- Dependencies: I2C regmap and legacy sysfs-group registration.
- Integration role: minimal monitor surface: source voltage, ADIN voltage, sense current, and associated alarm bits.
- Risks: current uses a nominal 1 mΩ sense resistor assumption only. Fault read path is destructive.
- Study notes: very similar structure to `ltc4222.c`, but single-channel and single-byte ADCs.

## `sources/bpf-next/drivers/hwmon/ltc4261.c`
- Purpose: SMBus hwmon driver for LTC4261 negative-voltage hot-swap controller.
- Important symbols: `ltc4261_update_device()` caches 10 registers; `ltc4261_get_value()` reconstructs 10-bit readings from split bytes for sense and two ADIN inputs. Alarm exposure duplicates UV/OV status on both voltage channels.
- Dependencies: SMBus byte data only; legacy sysfs group model.
- Integration role: provides a practical userspace view of a negative-voltage controller with two auxiliary ADC inputs.
- Risks: probe only verifies `STATUS` readability, not a full device ID. Fault clearing writes `~fault` to the FAULT register, which relies on device-specific semantics and is easy to misread.
- Study notes: comments explain why the same voltage alarms are reported for both `in1` and `in2`; that is deliberate ABI design, not duplication error.

## `sources/bpf-next/drivers/hwmon/ltc4282.c`
- Purpose: full-featured hwmon driver for LTC4282 high-current hot-swap controller, with voltage/current/power/energy monitoring, clock in/out support, debugfs fault logs, and complex muxed channel handling.
- Important symbols: `struct ltc4282_state` stores regmap, exported `clk_hw`, cached muxed channel state, shunt resistance, full-scale voltages, and energy enable. Helpers split by signal width and ABI: `ltc4282_read_*`, `ltc4282_write_*`, `ltc4282_vdd_source_enable()`, `ltc4282_setup()`, and debugfs show functions.
- Configuration/dependencies: uses many device properties: `adi,rsense-nano-ohms`, `adi,vin-mode-microvolt`, `adi,current-limit-sense-microvolt`, `adi,overvoltage-dividers`, `adi,undervoltage-dividers`, retry booleans, `adi,fault-log-enable`, `adi,fet-bad-timeout-ms`, and GPIO mode properties. Optional common-clock integration on both input and output sides.
- Integration role: more than a normal hwmon driver. It manages device policy/programming, publishes a clock provider, and adds debugfs fault-log files on the I2C device.
- Risks: VSOURCE and VDD share ADC registers and are mutually exclusive; the driver works around this with software caching, so bugs here would produce stale history/limits or confusing alarms. Several calculations are overflow-aware but still intricate. In `ltc4282_read_in()`, the `hwmon_in_min_alarm` branch for `VGPIO` calls `ltc4282_read_alarm()` without returning its result, then falls through to VSOURCE/VDD alarm handling; that looks like a real logic bug. Alarm reads often clear latches, so observer order matters.
- Study notes: understand the device mux first: channel 0 = VSOURCE, 1 = VDD, 2 = VGPIO. Then study cached-history synchronization in `ltc4282_cache_history()` / `ltc4282_cache_sync()`.

## `sources/bpf-next/drivers/hwmon/ltq-cputemp.c`
- Purpose: platform hwmon driver for the Lantiq VR9 v1.2 CPU temperature sensor.
- Important symbols: `CGU_GPHY1_CR` register access via SoC helpers `ltq_cgu_r32/w32`; `ltq_cputemp_enable()` powers sensor logic, `ltq_read()` decodes raw temperature with fixed `-38.0C` baseline and 0.5C steps.
- Dependencies: Lantiq SoC-specific register API from `<lantiq_soc.h>`.
- Integration role: very small platform driver registering one temperature input and `HWMON_C_REGISTER_TZ`.
- Risks: hardware-specific to `SOC_TYPE_VR9_2`; driver hard-fails elsewhere. No concurrency/locking because access is trivial MMIO-like helper calls.
- Study notes: this file is a good example of a SoC-local hwmon source rather than a generic bus-attached chip.

## `sources/bpf-next/drivers/hwmon/macsmc-hwmon.c`
- Purpose: dynamic hwmon driver for Apple Silicon SMC sensors, driven entirely by device-tree-described key lists and supporting temperatures, voltages, currents, power, and fans.
- Important symbols: `struct macsmc_hwmon_sensor`, `struct macsmc_hwmon_fan`, and aggregate `struct macsmc_hwmon`. Key parsing uses `apple_smc_get_key_info()` and runtime type dispatch. `macsmc_hwmon_read_key()` supports SMC types `'flt '` and `'ioft'`; fan writes support `'flt '` and `'ui8 '`.
- Configuration/dependencies: depends on Apple SMC MFD APIs and a child DT node enumerating sensor keys with properties like `apple,key-id`, `label`, `apple,fan-minimum`, `apple,fan-maximum`, `apple,fan-target`, and `apple,fan-mode`. Optional module parameter `fan_control` enables writable fan targets.
- Integration role: creates `hwmon_channel_info` arrays at runtime based on which DT-described keys successfully probe, making this driver highly platform-specific and data-driven.
- Risks: type support is intentionally narrow; unsupported SMC key types simply fail sensor creation. Fan control bypasses SMC policy when `fan_control=1`; write safety depends on min/max keys being present and accurate. The float conversion code handles overflow/saturation manually and is subtle.
- Study notes: the most important pattern is the two-phase build: parse SMC metadata per DT child, then synthesize `hwmon_channel_info` config arrays dynamically.

## `sources/bpf-next/drivers/hwmon/max1111.c`
- Purpose: SPI hwmon driver for MAX1110/1111/1112/1113 ADCs.
- Important symbols: `struct max1111_data` bundles reusable SPI message/transfer buffers protected by `drvdata_lock`. `max1111_read()` builds a one-byte control word, performs `spi_sync()`, validates returned framing bits, and reconstructs the 8-bit result.
- Configuration/dependencies: chip variant chosen from SPI device ID affects `lsb` scaling and control-bit channel shift. Optional exported helper `max1111_read_channel()` exists under `CONFIG_SHARPSL_PM`.
- Integration role: old-style driver that manually creates sysfs groups plus a separate `hwmon_device_register()`.
- Risks: uses legacy non-devm hwmon/sysfs registration. `name_show()` / `show_adc()` use `sprintf()` instead of `sysfs_emit()`. Returned readings assume fixed 2.048V/4.096V references.
- Study notes: the transfer is split into a write phase and a read phase in one SPI message; that is the core bus protocol detail.

## `sources/bpf-next/drivers/hwmon/max127.c`
- Purpose: hwmon driver for MAX127 multi-channel ADC with per-channel programmable range and polarity.
- Important symbols: `ctrl_byte[]` caches each channel’s control byte. `max127_select_channel()` writes the control byte, `max127_read_channel()` reads the 12-bit sample, and `max127_process_raw()` converts bipolar/unipolar encodings to millivolts.
- Configuration/dependencies: pure I2C transfer API, no SMBus helpers. No firmware data; channels start as unipolar half-range by default.
- Integration role: exposes `inX_input`, `inX_min`, and `inX_max` where min/max are not alarm thresholds but the configured measurement range endpoints.
- Risks: writes only modify cached control bytes; the actual device configuration takes effect on the next read, so sysfs min/max writes are deferred logically. That matches the design but is easy to misunderstand.
- Study notes: `in_min`/`in_max` here mean ADC range selection, not monitoring thresholds.

## `sources/bpf-next/drivers/hwmon/max16065.c`
- Purpose: hwmon driver family for MAX16065/66/67/68/70/71 system managers/monitors with many ADC channels, optional current sense, and programmable thresholds.
- Important symbols: `struct max16065_data` holds chip capabilities, cached ADCs/faults, per-limit arrays, ranges, and current-gain state. Helper macros `ADC_TO_MV`, `LIMIT_TO_MV`, `MV_TO_LIMIT`, and `ADC_TO_CURR` encode datasheet scaling.
- Configuration/dependencies: capabilities are table-driven by chip enum: number of ADCs, whether secondary thresholds exist, whether current monitoring exists. Probe reads scale registers to derive per-channel voltage ranges and inspects `MAX16065_SW_ENABLE` / `MAX16065_CURR_CONTROL`.
- Integration role: one driver supports six related chips by conditionally composing sysfs groups and caching polled state.
- Risks: update cache stores raw read errors directly into arrays, so callers must propagate negative values carefully. Secondary threshold meaning depends on `MAX16065_WARNING_OV`; the ABI group added at probe changes accordingly. Group visibility logic assumes fixed attribute ordering.
- Study notes: understanding probe-time capability discovery is essential; many visible files/attributes only exist if chip features and register bits enable them.

## `sources/bpf-next/drivers/hwmon/max1619.c`
- Purpose: regmap-backed hwmon driver for MAX1619 local/remote temperature monitor.
- Important symbols: `get_alarms()` reads both status and config because the OVERT polarity may be inverted by config. `max1619_temp_read()` and `max1619_chip_read()` implement temperature and update-interval/alarms ABI. `update_intervals[]` maps conversion-rate register values to milliseconds.
- Configuration/dependencies: custom `regmap_bus` wraps SMBus accesses because writes use offset register addresses on this chip. Includes classic I2C autodetect logic verifying config/status/manufacturer/chip ID.
- Integration role: exposes one local temp channel and one remote temp channel, plus chip-level update interval and alarms.
- Risks: the custom regmap write path adds register offsets (`+6` or `+2`), so any misunderstanding of device register aliasing would break writes. Detection is strict and address-scanned.
- Study notes: this file is a good example of using regmap even when the bus protocol is quirky.

## `sources/bpf-next/drivers/hwmon/max1668.c`
- Purpose: regmap-based hwmon driver for MAX1668/MAX1805/MAX1989 remote temperature sensors with multiple channels.
- Important symbols: `read_only` module parameter disables writable limits. `max1668_read()` handles temperature, min/max limits, alarms from two status registers, and a fault heuristic based on `STAT1` plus a 127C reading. Device variant controls `channels`.
- Configuration/dependencies: autodetection checks Maxim manufacturer/device IDs; a custom regmap bus handles SMBus read/write aliasing, with writes offset by `+11`.
- Integration role: one driver supports three related parts with either 3 or 5 channels.
- Risks: fault detection logic is heuristic, not a dedicated fault bit per remote channel. The write-offset regmap behavior is device-specific and nonobvious.
- Study notes: `max1668_is_visible()` is where per-variant channel count and read-only mode collapse into the exported hwmon ABI.

## `sources/bpf-next/drivers/hwmon/max197.c`
- Purpose: platform-data-driven hwmon driver for MAX197/MAX199 ADCs.
- Important symbols: `struct max197_data` stores per-channel control bytes and a platform callback `pdata->convert`. `max197_show_range()` / `max197_store_range()` manipulate channel polarity/range bits; `max197_show_input()` invokes the platform conversion callback and optionally scales raw values.
- Configuration/dependencies: requires `struct max197_platform_data` with a mandatory `convert` function. This is not a self-contained bus driver; board code must supply conversion transport.
- Integration role: wraps a board-specific conversion mechanism in a standard hwmon sysfs interface.
- Risks: range writes only change cached control bytes; actual sampling semantics depend entirely on the platform callback consuming that control byte correctly. Legacy manual sysfs/hwmon registration.
- Study notes: the separation between generic hwmon ABI and platform-specific transport is the defining design here.

## `sources/bpf-next/drivers/hwmon/max31722.c`
- Purpose: SPI hwmon driver for MAX31722/MAX31723 digital thermometers/thermostats.
- Important symbols: `max31722_set_mode()` writes config register with standby/continuous mode; `max31722_temp_show()` reads a 16-bit temperature value via `spi_w8r16()` and converts 12-bit fixed-point units to millidegrees C.
- Configuration/dependencies: always forces continuous 12-bit mode at probe and switches to standby on remove/suspend.
- Integration role: minimal single-temperature hwmon device with PM hooks.
- Risks: `spi_w8r16()` return value is treated as a little-endian 16-bit register image; that assumption must match controller/device behavior. No threshold/alarm support is exposed despite thermostat capability.
- Study notes: extremely small driver; most of the behavior is lifecycle mode management.

## `sources/bpf-next/drivers/hwmon/max31730.c`
- Purpose: hwmon driver for MAX31730 3-channel remote temperature sensor with channel enable, per-channel max/min limits, offset control, alarms, and autodetection.
- Important symbols: `struct max31730_data` caches original/current config and enable masks. `max31730_write_config()` preserves extrange handling while toggling STOP. `max31730_set_offset_enable()` and `max31730_set_channel_enable()` update per-channel bitmaps.
- Configuration/dependencies: SMBus byte/word access, OF match support, I2C autodetect. Probe caches original configuration and restores it via `devm_add_action_or_reset()`.
- Integration role: exports four temp channels in hwmon numbering: local plus three remote-style channels, with enable/offset support on nonzero channels.
- Risks: offset handling writes a shared `MAX31730_REG_TEMP_OFFSET` register while enabling/disabling per-channel bits; understanding whether offset storage is per-channel or multiplexed is important. Visibility marks `temp_min` writable only for channel 0 and read-only otherwise, which reflects chip asymmetry.
- Study notes: detection is conservative: it validates manufacturer/revision IDs and that low nibble bits of temperature/limit registers are zero.
