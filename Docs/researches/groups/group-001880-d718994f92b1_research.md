## `sources/bpf-next/drivers/hwmon/aht10.c`
- Purpose: minimal I2C `hwmon` driver for AHT10/AHT20/DHT20 humidity/temperature sensors, exposing `temp1_input`, `humidity1_input`, and chip `update_interval`.
- Important symbols: `enum aht10_variant`, `struct aht10_data`, `aht10_init()`, `aht10_read_values()`, and variant-specific setup in `aht10_probe()`. AHT20/DHT20 use 7-byte frames plus CRC8 (`crc8_populate_msb`, `AHT20_CRC8_POLY`); AHT10 uses 6-byte frames without CRC.
- Data path: probe initializes the sensor, does an initial measurement, then registers a `hwmon` device through `devm_hwmon_device_register_with_info()`. Reads are on-demand and cached until `min_poll_interval` expires.
- Conversion details: raw 20-bit humidity and temperature fields are unpacked from the frame; temperature becomes milli-Celsius via `((temp * 625) >> 15) * 10 - 50000`, humidity via `((hum * 625) >> 16) * 10`.
- Dependencies/integration: Linux I2C core, hwmon core, OF/I2C match tables, ktime-based throttling, CRC8 helper.
- Risks/study notes: no explicit locking around cached fields or the global CRC table; `aht10_interval_write()` clamps values instead of rejecting too-small intervals despite the comment; `aht10_polltime_expired()` requires strictly greater-than the interval.

## `sources/bpf-next/drivers/hwmon/amc6821.c`
- Purpose: regmap-based `hwmon` driver for TI AMC6821 fan controller / local+remote temperature monitor, with optional thermal cooling-device integration from DT.
- Important symbols: dense register/bit definitions, `struct amc6821_data`, `amc6821_temp_*`, `amc6821_fan_*`, `amc6821_pwm_*`, `amc6821_get_auto_point_temps()`, and `set_slope_register()` for the chip’s temperature-to-PWM curve.
- Integration role: exposes temp/fan/pwm channels through `hwmon_chip_info`; adds extra sysfs attributes for auto-points via `ATTRIBUTE_GROUPS(amc6821)`; optionally parses a `fan` child node for `cooling-levels` and registers a thermal cooling device.
- Configuration flow: `amc6821_detect()` validates device IDs on scanned addresses; `amc6821_init_client()` programs operating mode, polarity, interrupt bits, and optionally forces software duty-cycle mode when DT cooling levels exist.
- Dependencies: I2C SMBus/regmap, hwmon `with_info` API, DT PWM polarity flags, OF platform population for the `"tsd,mule"` compatible, thermal cooling framework.
- Risks/study notes: behavior depends heavily on register bit encodings and slope math; only multi-register auto-point operations are mutex-protected; module parameters `pwminv` and `init` override per-device description and affect all instances.

## `sources/bpf-next/drivers/hwmon/applesmc.c`
- Purpose: platform/port-I/O driver for Intel Apple SMC, covering hwmon-style sensors plus accelerometer input, fan control, ambient light, and keyboard backlight.
- Important symbols: low-level transaction helpers `wait_status()`, `send_byte()`, `read_smc()`, `write_smc()`; register-cache model `struct applesmc_entry` and global `smcreg`; dynamic sysfs node builders `applesmc_create_nodes()` / `applesmc_destroy_nodes()`.
- Integration role: module init claims I/O ports `0x300-0x31f`, registers a platform driver/device, builds custom sysfs files directly on the platform device, registers a hwmon device, an input polled accelerometer, and an LED class device for keyboard backlight.
- Discovery model: SMC keys are enumerated lazily via `APPLESMC_GET_KEY_BY_INDEX_CMD` and cached; temperature keys are indexed by scanning the keyspace between `"T"` and `"U"` and filtering for type `"sp78"`.
- Dependencies: raw x86 port I/O, DMI whitelist, mutex-protected SMC access, input polling, workqueue for LED writes, PM resume/restore hooks.
- Risks/study notes: nearly all driver state is global/singleton (`pdev`, `hwmon_dev`, `smcreg`, `key_at_index`), so the code assumes one device instance; light-sensor parsing uses a static cached data length; sysfs surface is custom rather than the modern `hwmon_chip_info` API.

## `sources/bpf-next/drivers/hwmon/aquacomputer_d5next.c`
- Purpose: multi-device HID `hwmon` driver for Aquacomputer products, handling both report-driven devices and legacy feature-report devices.
- Important symbols: `enum kinds`, the large offset/label tables, and `struct aqc_data`, which parameterizes each product’s report layout, control-report format, sensor counts, labels, and checksum handling.
- Data paths: normal devices update sensor caches in `aqc_raw_event()` from incoming HID report `0x01`; legacy devices (`aquastreamxt`, `poweradjust3`, `highflow`) are polled via `aqc_legacy_read()`. Writable controls use feature reports through `aqc_get_ctrl_data()` / `aqc_send_ctrl_data()`.
- Integration role: `aqc_probe()` selects the per-product layout from USB product ID, filters special composite HID cases (`aquaero`, `leakshield`), allocates the control buffer, registers hwmon channels dynamically via visibility checks, and exposes serial/firmware/power-cycle info in debugfs.
- Dependencies: HID raw requests, CRC16/USB for control reports on most devices, hwmon read/read_string/write ops, late driver init (`late_initcall`) so the HID stack is ready first.
- Risks/study notes: correctness is table-driven and offset-sensitive; for non-legacy devices, reads return `-ENODATA` until a status report arrives; shared mutable state (`buffer`, cached arrays) has no explicit locking, so concurrent hwmon accesses and raw events rely on benign races.

## `sources/bpf-next/drivers/hwmon/as370-hwmon.c`
- Purpose: very small platform `hwmon` driver for the Synaptics AS370 on-chip PVT block, exporting only temperature input.
- Important symbols: `CTRL`/`STS` register definitions, `init_pvt()`, and `as370_hwmon_read()`.
- Integration role: probe maps one MMIO resource, runs a fixed init sequence (`PD`, `T_SEL`, `EN` toggling), then registers a single-channel hwmon device via `devm_hwmon_device_register_with_info()`.
- Dependencies: platform bus, OF match `"syna,as370-hwmon"`, relaxed MMIO access, hwmon core.
- Conversion/study notes: raw status bits `[11:0]` are converted to milli-Celsius with `DIV_ROUND_CLOSEST(val * 251802, 4096) - 85525`.
- Risks: the code ignores the `EOC` bit entirely and reads whatever is in `STS`; there is no runtime re-trigger or status validation beyond the one-time init.

## `sources/bpf-next/drivers/hwmon/asb100.c`
- Purpose: classic lm_sensors-style I2C hwmon driver for Asus ASB100/ASB100-A, including banked register access, two LM75-like temperature subclients, fan divisors, VID, alarms, and optional PWM1.
- Important symbols: conversion helpers (`IN_TO_REG`, `FAN_TO_REG`, `TEMP_TO_REG`, `ASB100_PWM_TO_REG`), `struct asb100_data`, bank-aware `asb100_read_value()` / `asb100_write_value()`, and periodic cache refresh in `asb100_update_device()`.
- Integration role: detection checks vendor/chip IDs, probe creates dummy I2C subclients from `ASB100_REG_I2C_SUBADDR`, initializes monitoring, installs a large manual sysfs attribute group, then registers a hwmon device.
- Dependencies: I2C SMBus byte/word helpers, legacy sysfs attribute macros, `lm75.h` helpers for external temperature channels, hwmon VID helper (`vid_from_reg`, `vid_which_vrm`).
- Study notes: temperatures 2 and 3 are accessed through subclient devices and use LM75 format; fan divisor writes preserve the effective minimum RPM by converting the threshold before/after divisor changes.
- Risks: driver cannot distinguish ASB100-A from ASB100 even though PWM exists only on `-A`; register access relies on manual bank switching and extra dummy clients; the whole implementation uses older hand-built sysfs/hwmon patterns instead of the modern channel-info API.

## `sources/bpf-next/drivers/hwmon/asc7621.c`
- Purpose: table-driven hwmon driver for Andigilog aSC7621/aSC7621a, with a large synthetic sysfs surface covering voltages, fans, temps, PWM control, automatic zones, PECI settings, and smoothing knobs.
- Important symbols: `struct asc7621_param`, the `asc7621_params[]` descriptor table, `asc7621_register_priorities[]`, and the many generic show/store handlers (`show_bitmask`, `show_fan16`, `show_temp10`, `store_pwm_enable`, etc.).
- Integration role: `sm_asc7621_init()` builds a register-priority map from the parameter table; probe initializes the chip, creates one sysfs file per descriptor, and registers a hwmon class device.
- Dependencies: SMBus byte-data access, manual sysfs file creation, custom format/conversion logic instead of `hwmon_chip_info`.
- Study notes: most driver behavior is encoded declaratively in `asc7621_params[]`; multi-register fields use arrays in `msb/lsb/mask/shift`, with helper macros `PREAD`, `PWRITE`, and `PWRITEM` to describe attributes compactly.
- Risks: `asc7621_update_device()` appears inconsistent for low-priority refreshes, iterating over `ARRAY_SIZE(asc7621_params)` and indexing `asc7621_register_priorities[i]` / `data->reg[i]` as if `i` were a register number; high-priority refresh uses register addresses directly. That makes low-priority caching a likely correctness hotspot.

## `sources/bpf-next/drivers/hwmon/aspeed-g6-pwm-tach.c`
- Purpose: combined AST2600/AST2700 PWM framework driver plus hwmon fan-tach monitor for the newer Aspeed PWM/TACH IP block.
- Important symbols: PWM register model (`PWM_ASPEED_CTRL`, `PWM_ASPEED_DUTY_CYCLE`), tach register model (`TACH_ASPEED_CTRL`, `TACH_ASPEED_STS`), `aspeed_pwm_apply()`, `aspeed_pwm_get_state()`, and hwmon handlers around `aspeed_get_fan_tach_ch_rpm()`.
- Integration role: probe enables clock/reset, registers a 16-channel PWM chip via the generic PWM framework, parses DT child nodes with `tach-ch`, initializes tach channels, then registers a hwmon device exposing `fanX_input` and `fanX_div`.
- Dependencies: PWM subsystem, hwmon `with_info` API, platform clock/reset APIs, DT child-node parsing, direct MMIO.
- Study notes: PWM period is implemented with fixed maximum `DUTY_CYCLE_PERIOD` for better duty resolution; `duty_pt == 0` disables the PWM clock, and `duty_pt >= period+1` is normalized to “always active” by programming equal rise/fall points.
- Risks: `struct aspeed_pwm_tach_data` stores a single `tach_divisor` shared by all channels, but `fan_div` is exposed per channel and RPM conversion also uses that shared field, so per-channel divisor changes can affect other channels’ reported RPM math.

## `sources/bpf-next/drivers/hwmon/aspeed-pwm-tacho.c`
- Purpose: older AST2400/AST2500 Aspeed PWM + tach driver using regmap, manual hwmon sysfs groups, and optional thermal cooling devices from DT.
- Important symbols: large register/mask tables, `struct aspeed_pwm_tacho_data`, the `type_params[]` / `pwm_port_params[]` descriptor tables, and helpers such as `aspeed_set_pwm_port_fan_ctrl()` and `aspeed_get_fan_tach_ch_rpm()`.
- Integration role: probe maps registers, sets up regmap over MMIO, deasserts reset, enables the controller clock, creates one default PWM/tach “type” (`TYPEM`), parses each DT child fan node (`reg`, `aspeed,fan-tach-ch`, optional `cooling-levels`), and registers hwmon groups plus thermal cooling devices.
- Dependencies: regmap, platform clock/reset, hwmon sysfs groups, thermal OF cooling-device registration, DT-driven fan topology.
- Study notes: tach reads are serialized with `tach_lock` because all channels share `ASPEED_PTCR_RESULT`; fan RPM measurement is explicit trigger/poll/convert rather than interrupt-driven. PWM duty is stored as raw 0-255 “fan control” and mapped into rise/fall points using the configured PWM type period.
- Risks: only `TYPEM` is initialized in this file, so all PWM ports created here implicitly depend on that single timing profile; visibility of both PWM and fan attributes is entirely DT-driven, and tach timeout behavior depends on the computed measurement-period math.
