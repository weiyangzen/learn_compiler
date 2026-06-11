## `sources/bpf-next/drivers/hwmon/abituguru.c`
- Purpose: hwmon platform driver for early Abit uGuru chips (rev1/rev2), exposing voltage, temperature, fan, and PWM control via ISA I/O ports at `0x00e0`; control of CPU/RAM voltage/frequency is explicitly unsupported.
- Important symbols/config: bank/register protocol constants (`ABIT_UGURU_*BANK`, `*_STATUS_*`), polling/retry knobs (`WAIT_TIMEOUT`, `MAX_RETRIES`, `MAX_TIMEOUTS`), sensor typing enums, scaling tables for bank1/bank2/PWM, and module params `force`, `bank1_types[]`, `fan_sensors`, `pwms`, `verbose`.
- Core logic: low-level transaction helpers `abituguru_wait`, `abituguru_ready`, `abituguru_send_address`, `abituguru_read`, `abituguru_write`; destructive-but-restored type probing in `abituguru_detect_bank1_sensor_type`; heuristic detection of fan sensor/PWM counts; dynamic construction of sysfs attributes from sensor templates.
- Dependencies/integration: uses raw port I/O (`inb/outb`), DMI vendor check, platform device/driver registration, suspend/resume PM hooks, and classic hwmon/sysfs file creation rather than `hwmon_device_register_with_info`.
- Risks/study notes: detection is heuristic and touches live hardware settings before restoring them; many paths tolerate transient timeouts and can return cached/stale data; sysfs name buffer sizing is manual; probe order intentionally mirrors BIOS/UI ordering, so sensor numbering is not simple register order.

## `sources/bpf-next/drivers/hwmon/abituguru3.c`
- Purpose: hwmon platform driver for uGuru revision 3 chips on newer Abit boards; this version is read-only for sensor values/settings.
- Important symbols/config: uGuru3 protocol/bank constants (`SETTINGS_BANK`, `SENSORS_BANK`, `MISC_BANK`, `BOARD_ID`), status bits, `ABIT_UGURU3_WAIT_TIMEOUT`, and a large static motherboard table mapping board IDs/DMI names to sensor labels, ports, types, and conversion factors.
- Core logic: protocol synchronization via `abituguru3_synchronize`; generic reads through `abituguru3_read` and `abituguru3_read_increment_offset`; cache refresh in `abituguru3_update_device`; probe reads motherboard ID, matches sensor table, then dynamically creates per-sensor sysfs files (`in/temp/fan` plus labels and alarm/mask state).
- Dependencies/integration: raw ISA port I/O, DMI probing with fallback manual detection, platform driver/device registration, simple PM suspend/resume locking, hwmon registration after per-board sensor map selection.
- Risks/study notes: support quality depends heavily on the static board table and DMI aliases; unknown board IDs fail probe; comments note DMI matching is incomplete and manual detection is temporary; settings are exposed read-only even when decoded, reflecting conservative hardware handling.

## `sources/bpf-next/drivers/hwmon/acpi_power_meter.c`
- Purpose: ACPI 4.0 power meter hwmon driver exposing average power, cap, cap limits, averaging interval, trip thresholds, metadata, and optional domain-device links.
- Important symbols/config: ACPI methods `_PMC`, `_PMM`, `_GAI`, `_GHL`, `_PTP`, `_SHL`, `_PAI`, `_PMD`; capability flags (`POWER_METER_CAN_*`), notification codes (`METER_NOTIFY_*`), global knobs `cap_in_hardware` and module param `force_cap_on`.
- Core logic: `read_capabilities` parses `_PMC` into `struct acpi_power_meter_capabilities` plus strings; `update_meter/cap/avg_interval` cache ACPI readings; `set_trip`, `set_cap`, `set_avg_interval` push configuration back; hwmon callbacks gate visibility based on capabilities; ACPI notify handler rebuilds hwmon registration on config changes and emits sysfs/netlink notifications.
- Dependencies/integration: ACPI companion platform driver, hwmon `read/write/is_visible` API plus extra attribute group, DMI whitelist enabling hardware capping, optional ACPI IPMI wait on Dell systems, sysfs symlink export for `_PMD` power-domain devices.
- Risks/study notes: behavior depends on firmware correctness and return semantics of ACPI methods; capability changes trigger unregister/re-register in notification path; “unsafe software power cap” is explicitly hidden unless DMI-approved or forced; several attributes return `"unknown"` instead of numbers when firmware omits values.

## `sources/bpf-next/drivers/hwmon/ad7314.c`
- Purpose: minimal SPI hwmon driver for AD7314/ADT7301/ADT7302 digital temperature sensors, exporting only `temp1_input`.
- Important symbols/config: variant enum from SPI device ID, temperature masks/leading-zero checks for AD7314 vs ADT7301/7302, and per-variant conversion rules (`250 mC` LSB for AD7314, `31.25 mC` LSB for ADT730x).
- Core logic: `ad7314_spi_read` performs a 16-bit SPI read and byte-swaps; `ad7314_temperature_show` validates framing bits, sign-extends the sensor payload, converts to millidegrees, and rejects invalid reads with `-EIO`.
- Dependencies/integration: SPI subsystem with `spi_device_id` matching only; uses `devm_hwmon_device_register_with_groups` and a single attribute group.
- Risks/study notes: no caching or locking, so every sysfs read hits SPI; correctness depends on `driver_data` variant selection; invalid leading zero patterns are treated as hard read errors rather than ignored samples.

## `sources/bpf-next/drivers/hwmon/ad7414.c`
- Purpose: I2C hwmon driver for Analog Devices AD7414 temperature monitor with programmable high/low thresholds and alarm bits.
- Important symbols/config: register set `TEMP/CONF/T_HIGH/T_LOW`, cached struct fields `temp_input` and `temps[]`, conversion helper `ad7414_temp_from_reg`, and hard-coded update interval of `1.5s`.
- Core logic: `ad7414_update_device` refreshes the temperature word and threshold bytes under a mutex; sysfs exposes input, min/max thresholds, and alarm bits derived from bits 3 and 4 of the temperature register; writes clamp user temperatures to `-40C..85C` before converting to whole-degree register values.
- Dependencies/integration: SMBus byte/read-word-swapped operations, optional OF match `adi,ad7414`, `devm_hwmon_device_register_with_groups`.
- Risks/study notes: write paths ignore SMBus write return values and still return success count; thresholds are only 1C granularity while live temperature uses quarter-degree data; the probe powers the chip up by clearing config bit 7.

## `sources/bpf-next/drivers/hwmon/ad7418.c`
- Purpose: combined hwmon driver for AD7416/AD7417/AD7418, exposing one temperature sensor plus optional ADC input channels depending on chip variant.
- Important symbols/config: chip enum selects `adc_max` and attribute group; channel-selection bits in `AD7418_REG_CONF`; register arrays `AD7418_REG_TEMP[]`; LM75 conversion macros are reused via `lm75.h`.
- Core logic: `ad7418_update_device` switches the chip into temp mode, reads temp registers, then iterates ADC channels by rewriting config channel bits and reading `AD7418_REG_ADC`; sysfs exposes `temp1_input`, writable `temp1_max`/`temp1_max_hyst`, and `inX_input` for ADC channels.
- Dependencies/integration: I2C/SMBus byte + word operations, OF match data to choose variant, microsecond delays between mux changes and reads, `devm_hwmon_device_register_with_groups`.
- Risks/study notes: update path rewrites chip configuration on each refresh and restores it at the end; restore uses `i2c_smbus_write_word_swapped` to `AD7418_REG_CONF`, which is notable because config writes elsewhere are byte writes; ADC values are converted with a fixed 2.5 V scale visible in `adc_show`.

## `sources/bpf-next/drivers/hwmon/adc128d818.c`
- Purpose: I2C hwmon driver for TI ADC128D818 system monitor, exposing up to 8 voltage inputs plus temperature depending on operating mode.
- Important symbols/config: register map for input/current/min/max/temp/alarm/config, `num_inputs[]` by mode, optional `vref` regulator support, optional DT property `ti,mode`, and normalized cached arrays `in[3][8]` / `temp[3]`.
- Core logic: `adc128_update_device` refreshes measured/limit registers and accumulates alarm bits; visibility callback hides unavailable channels by mode and hides temperature in mode `1`; write handlers convert millivolts/temperature back into byte-sized limit registers.
- Dependencies/integration: SMBus byte and word-swapped reads, I2C autodetect via manufacturer/device ID and unused-bit checks, regulator framework for external reference voltage, OF matching, `devm_hwmon_device_register_with_groups`.
- Risks/study notes: `data->alarms |= rv` accumulates alarms until a user reads and clears individual bits, so state is edge-latched in software rather than mirroring hardware exactly; `temp1_max_alarm` shares index `7` with `in7_alarm`, implying the visible attribute set must rely on mode gating to avoid ambiguity; chip init resets registers to defaults before applying mode/vref.

## `sources/bpf-next/drivers/hwmon/adcxx.c`
- Purpose: generic SPI hwmon driver for National Semiconductor ADCxx1/2/4/8S converters, exposing channel voltages and a user-adjustable reference voltage.
- Important symbols/config: `struct adcxx` stores channel count and `reference` in mV; SPI ID table encodes number of channels; sysfs attributes are manually created from a static `ad_input[]` table.
- Core logic: `adcxx_show` performs either plain `spi_read` for single-channel parts or `spi_write_then_read` with channel-select bits for multichannel parts, then scales 12-bit raw data by the current reference; `in_max` acts as the reference-voltage knob rather than a hardware limit.
- Dependencies/integration: SPI subsystem, manual `device_create_file` / `hwmon_device_register`, mutex for serialized transfers.
- Risks/study notes: no devm-managed hwmon/sysfs setup, so cleanup is manual; all device variants are treated as 12-bit with lower-resolution parts relying on zeroed low bits; exported `in_max` is semantic overload for reference voltage, not a sensor threshold.

## `sources/bpf-next/drivers/hwmon/adm1025.c`
- Purpose: I2C hwmon driver for ADM1025/ADM1025A and NE1619, exposing six voltages, two temperatures, alarms, and CPU VID decoding.
- Important symbols/config: register map for voltage/temp/VID/status/config, per-input scaling table `in_scale[]`, VID handling via `hwmon-vid.h`, and optional extra attribute group for `in4` depending on config bit `0x20`.
- Core logic: `adm1025_update_device` refreshes all registers every 2 seconds; sysfs converts scaled voltage and signed-temperature registers; writable min/max temperature and voltage limits push directly to chip registers; `cpu0_vid` uses combined `VID`/`VID4` bits and user-adjustable `vrm`.
- Dependencies/integration: I2C autodetect by ID + unused-bit checks, legacy `I2C_CLASS_HWMON` scanning, `devm_hwmon_device_register_with_groups`.
- Risks/study notes: init mutates default high-limit registers if they are zero to suppress bogus alarms; update path does not check SMBus read failures before caching bytes; presence of `in4` is multiplexed with VID4, so feature surface depends on config state at probe time.

## `sources/bpf-next/drivers/hwmon/adm1026.c`
- Purpose: large-feature I2C hwmon driver for ADM1026, covering 17 voltages, 8 fans/dividers, up to 3 temperatures, PWM/DAC output, VID, GPIO state/masks, and alarm masks.
- Important symbols/config: extensive register tables for analog, fan, temp, GPIO, mask, config, and EEPROM-adjacent locations; module params for GPIO role/polarity/fan muxing; dual cache intervals (`1s` sensor data, `5 min` config data); conversion macros for scaled rails, fans, PWM/DAC, and `-12V` offset handling.
- Core logic: `adm1026_update_device` splits fast-changing sensor refresh from slower config refresh; many sysfs handlers directly mirror register programming for limits, dividers, offsets, auto-fan thresholds, critical temps, GPIO masks/state, and PWM mode; `adm1026_init_client` inspects and optionally rewrites GPIO muxing, enables monitoring, and seeds PWM auto minimum to safe `255`.
- Dependencies/integration: I2C detection by company/version registers, `hwmon-vid.h`, manual GPIO policy via module params, `devm_hwmon_device_register_with_groups`, multiple attribute groups selected by `CFG1_AIN8_9` (either `in8/in9` or `temp3` surface).
- Risks/study notes: very stateful driver with many writable controls and hardware multiplexing; helper `adm1026_write_value` silently ignores EEPROM-space writes (`reg >= 0x80`), so callers assume only RAM registers; several sysfs attributes (`pwm2/pwm3`, temp auto PWM points) alias the same underlying PWM1 hardware behavior, which is easy to misread as independent channels.

## `sources/bpf-next/drivers/hwmon/adm1029.c`
- Purpose: I2C hwmon driver for rare ADM1029 parts, exposing three temperatures, two fan tach inputs, minimum fan thresholds, and programmable fan divisors.
- Important symbols/config: manufacturer/config/support registers used for detection, register arrays for temperature/fan/fan-div refresh, `DIV_FROM_REG` extracted from top config bits, and a simple 2-second cache.
- Core logic: `adm1029_update_device` bulk-reads temperature, fan, and divisor registers; sysfs provides read-only temperatures/min/max and fan values, plus writable `fan1_div`/`fan2_div` by editing the high two bits of fan config registers.
- Dependencies/integration: SMBus byte ops only, legacy address scanning across `0x28..0x2f`, `devm_hwmon_device_register_with_groups`.
- Risks/study notes: detection relies on a combination of manufacturer ID, “major revision” nibble, installed-temperature bitmask, and fan support register because there is no strong chip ID; fan RPM conversion returns `0` for several special cases (`fan==0`, `fan==255`, divisor bits unset), collapsing different fault/absent states into one userspace value.
