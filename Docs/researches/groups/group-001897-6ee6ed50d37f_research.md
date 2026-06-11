## `sources/bpf-next/drivers/hwmon/sht4x.c`
- Purpose: I2C hwmon driver for Sensirion SHT4x, exposing temperature, humidity, update interval, and heater control through hwmon plus custom sysfs attributes.
- Important symbols: `struct sht4x_data` caches sensor state; `sht4x_read_values()` handles measurement timing, CRC8 validation, raw-to-milliunit conversion, and heater-followup reads; heater command bytes encode power/time combinations.
- Dependencies/integration: Uses plain I2C (`I2C_FUNC_I2C` required), Linux CRC8 helpers, hwmon `read/write/is_visible` callbacks, and an attribute group for `heater_enable`, `heater_power`, `heater_time`; probe resets the chip and registers one temp, one humidity, and chip update interval channel.
- Risks/study notes: No locking protects shared state across hwmon reads and sysfs writes; `heater_enable_store()` returns `0` on success instead of `count`; min/max constants are defined but not enforced on computed results; `data_pending`/`heating_complete` logic is the key path to study for post-heater measurements.

## `sources/bpf-next/drivers/hwmon/shtc1.c`
- Purpose: hwmon driver for SHTC1/SHTW1/SHTC3 temperature/humidity sensors with selectable blocking/nonblocking and high/low precision measurement modes.
- Important symbols: `struct shtc1_data` stores command choice, wait time, cached readings, and `shtc1_platform_data`; `shtc1_select_command()` maps chip/setup mode to the correct command bytes and nonblocking delay.
- Dependencies/integration: Probe verifies raw I2C support, reads and validates the ID register, consumes DT properties `sensirion,blocking-io` and `sensirion,low-precision` or platform data, and registers `temp1_input` and `humidity1_input`.
- Risks/study notes: No CRC checking is implemented on the 6-byte response; caching is mutex-protected and refreshed every `HZ/10`; chip variant differences mainly affect ID matching and nonblocking wait times.

## `sources/bpf-next/drivers/hwmon/sis5595.c`
- Purpose: legacy SiS5595 southbridge hwmon driver exposing ISA-mapped voltages, fans, temperature, and alarms, discovered indirectly through PCI config space.
- Important symbols: `struct sis5595_data` holds cached ISA register values; `sis5595_read_value()`/`sis5595_write_value()` serialize ISA index/data port access; conversion helpers encode LM78-like voltage/fan/temp formats.
- Dependencies/integration: PCI probe checks blacklist devices, enables the HWM block, then instantiates a platform device/driver pair; sysfs groups are chosen based on chip revision and pin muxing, with `in4` or `temp1` mutually selected on rev2 chips.
- Risks/study notes: Global `s_bridge` and `pdev` make this effectively single-instance; PCI probe intentionally returns `-ENODEV` after setup so another PCI driver can bind; resource and lifetime handling are manual, not fully devm-managed; alarm bit 15 is shared with the rev2 temp/in4 multiplexing model.

## `sources/bpf-next/drivers/hwmon/sl28cpld-hwmon.c`
- Purpose: simple regmap-backed hwmon frontend for a Kontron SL28 CPLD fan counter.
- Important symbols: `sl28cpld_hwmon_read()` reads one register, interprets `FAN_SCALE_X8`, extracts the 7-bit value, and converts the 1-second count to RPM assuming 2 pulses/revolution.
- Dependencies/integration: Requires a parent device exposing a `regmap` and a child `reg` property giving the offset; registers one read-only fan channel via `devm_hwmon_device_register_with_info()`.
- Risks/study notes: The pulse-per-revolution assumption is fixed in code; only `hwmon_fan_input` is supported; visibility is globally hard-coded to `0444`.

## `sources/bpf-next/drivers/hwmon/smpro-hwmon.c`
- Purpose: hwmon frontend for Ampere SMPro logical power/thermal telemetry, exposing multiple temperature, voltage, current, and power channels with labels.
- Important symbols: Static `temperature[]`, `voltage[]`, `curr_sensor[]`, and `power[]` tables define register maps and labels; `smpro_read_*()` functions apply per-class scaling such as signed temperatures and split watt/milliwatt power registers.
- Dependencies/integration: Platform child consumes a parent `regmap` and registers a multi-channel hwmon device with `read`, `read_string`, and `is_visible`; temp visibility is runtime-filtered by probing for invalid `0xFFFF` register values.
- Risks/study notes: Only temperature visibility is dynamically suppressed; voltage/current/power channels are assumed to exist if declared; signed temperature decoding via `sign_extend32(value, 8)` is worth verifying against hardware bit width expectations.

## `sources/bpf-next/drivers/hwmon/smsc47b397.c`
- Purpose: Super-I/O/ISA hwmon driver for SMSC LPC47B397-compatible chips exposing four temperatures and four fans.
- Important symbols: Super-I/O helpers (`superio_enter`, `superio_select`, `superio_inb/outb`) discover the logical device and base address; `smsc47b397_update_device()` caches temperature bytes and 16-bit fan counters.
- Dependencies/integration: Module init probes the Super-I/O ID, allocates a platform device with I/O resources, then a platform driver claims the two-byte runtime register window and registers hwmon groups.
- Risks/study notes: `force_id` can override hardware detection; there are no writable controls; global `pdev` means one managed instance; fan value conversion uses `90000 * 60 / reg`, so raw register semantics are central to validating readings.

## `sources/bpf-next/drivers/hwmon/smsc47m1.c`
- Purpose: fan/PWM hwmon driver for several SMSC Super-I/O families, including a third fan/PWM path on `smsc47m2`-type hardware.
- Important symbols: `struct smsc47m1_data` caches fan counts, preload thresholds, dividers, alarms, and PWM registers; `smsc47m1_handle_resources()` selectively checks/requests only the specific I/O subregions the driver needs.
- Dependencies/integration: Super-I/O detection identifies chip type, may temporarily enable the logical device, then `platform_driver_probe()` attaches a platform device carrying `smsc47m1_sio_data`; sysfs groups are created only for hardware-enabled fan/PWM pins.
- Risks/study notes: Alarm reads clear status bits as a side effect; `smsc47m1_restore()` tries to return the logical device to its original activation state on exit; `fan_div_store()` contains a `BUG()` default path for impossible indices, so indexing assumptions matter.

## `sources/bpf-next/drivers/hwmon/smsc47m192.c`
- Purpose: SMBus hwmon driver for SMSC47M192-compatible monitoring blocks, with eight voltages, three temperatures, per-channel limits/offsets, VID, VRM, and alarms.
- Important symbols: `SCALE()`, `IN_FROM/TO_REG()`, and `TEMP_FROM/TO_REG()` implement chip-specific encoding; `smsc47m192_update_device()` also handles the shared offset-register/SFR-bit logic for temp1 vs temp2 offsets.
- Dependencies/integration: Uses SMBus byte-data transactions, performs explicit detect-time signature checks, initializes the chip into cycle mode, and conditionally exposes the `in4` group only when pin 110 is used as voltage input instead of `VID4`.
- Risks/study notes: `temp_offset[0]` and `temp_offset[1]` share one hardware register, so writing one can zero the other; most store paths do not check SMBus write return values; `vrm` is mutable sysfs state used only for `cpu0_vid` conversion.

## `sources/bpf-next/drivers/hwmon/sparx5-temp.c`
- Purpose: MMIO/clock-backed hwmon temperature driver for the Microchip Sparx5 SoC thermal sensor.
- Important symbols: `s5_temp_enable()` programs `TEMP_CFG_CYCLES` from the clock rate and sets `TEMP_CFG_ENA`; `s5_read()` reads `TEMP_STAT`, requires `TEMP_STAT_VALID`, and applies the datasheet temperature formula.
- Dependencies/integration: Probe maps one platform resource, enables the clock, initializes the sensor, and registers one hwmon temp channel plus `HWMON_C_REGISTER_TZ`.
- Risks/study notes: Read path returns `-EAGAIN` until the valid bit is set; there is no explicit shutdown/suspend handling; all scaling is derived from the register documentation in comments.

## `sources/bpf-next/drivers/hwmon/spd5118.c`
- Purpose: combined hwmon and NVMEM driver for JEDEC SPD5118 DDR5 hub/temperature-sensor devices, including EEPROM page access.
- Important symbols: `struct spd5118_data` tracks `regmap`, NVMEM lock, and addressing mode; `spd5118_temp_from_reg()/to_reg()` handle 0.25°C units; `spd5118_nvmem_read_page()` translates logical EEPROM offsets into 8-page register windows for 8-bit or 16-bit addressing.
- Dependencies/integration: Uses regmap heavily, registers a read-only NVMEM provider and a hwmon temp channel with limits/alarms/enable, supports optional detection scans, and has PM hooks that disable the sensor while carefully managing regcache state.
- Risks/study notes: Alarm reads are destructive because `spd5118_read_alarm()` clears latched status bits when set; 16-bit register mode is only supported if the I2C adapter has true `I2C_FUNC_I2C`; probe logic includes page-reset handling for controllers that hide volatile registers when a nonzero page is selected.

## `sources/bpf-next/drivers/hwmon/stts751.c`
- Purpose: STTS751 hwmon driver with limit configuration, conversion-rate control, SMBus alert handling, and careful temperature readout logic.
- Important symbols: `struct stts751_priv` stores limits, hysteresis, resolution/config state, alert cache, and notification flags; `stts751_update_temp()` uses a high/low/high reread pattern to avoid mixed-sample temperature values; `stts751_update_alert()` compensates for status bits that clear on read despite datasheet expectations.
- Dependencies/integration: Probe reads chip config/limits, optionally toggles the SMBus-timeout behavior via device property, enables monitoring, registers temp sysfs attributes, and wires in `i2c_driver.alert` for SMBus Alert responses with `sysfs_notify()` and `KOBJ_CHANGE`.
- Risks/study notes: Alert handling is subtle because cache invalidation depends on conversion timing and destructive status reads; interval changes deliberately sequence resolution and rate updates to avoid transient invalid hardware states; there is no explicit interrupt request, only SMBus Alert protocol support.

## `sources/bpf-next/drivers/hwmon/surface_fan.c`
- Purpose: Surface System Aggregator Module fan hwmon bridge exposing SSAM-reported RPM as a standard fan input.
- Important symbols: `SSAM_DEFINE_SYNC_REQUEST_CL_R(__ssam_fan_rpm_get, ...)` defines the transport request; `surface_fan_hwmon_read()` issues that request and converts little-endian RPM data.
- Dependencies/integration: Binds to an SSAM device ID, registers a single read-only hwmon fan channel, and depends entirely on the Surface Aggregator device framework.
- Risks/study notes: The read callback does not branch on `type/attr`, so correctness relies on hwmon only invoking supported combinations; there is no caching, so every read issues a synchronous SSAM request.

## `sources/bpf-next/drivers/hwmon/surface_temp.c`
- Purpose: Surface Aggregator thermal subsystem driver exporting up to 16 SSAM temperature channels with labels.
- Important symbols: `ssam_tmp_get_available_sensors()` fetches the presence bitmask; `ssam_tmp_get_temperature()` converts 0.1 K units to milli-Celsius; `ssam_tmp_get_name()` validates null termination when copying the fixed-size name field.
- Dependencies/integration: Probe enumerates available sensors, fetches names per channel, stores them in `struct ssam_temp`, and registers a statically declared 16-channel hwmon temp table filtered at runtime by `is_visible`.
- Risks/study notes: The 16-channel limit and 18-byte name buffer are protocol observations encoded into the driver; probe fails if any name query fails; temperature reads are uncached synchronous SSAM operations.

## `sources/bpf-next/drivers/hwmon/sy7636a-hwmon.c`
- Purpose: tiny hwmon frontend exposing the SY7636A PMIC thermistor readout as a temperature sensor.
- Important symbols: `sy7636a_read()` reads `SY7636A_REG_TERMISTOR_READOUT` through regmap and scales it to milliunits by multiplying by 1000.
- Dependencies/integration: Probe requires a parent regmap from the SY7636A MFD and successfully enables the `"vcom"` regulator before registering one read-only temp channel with thermal-zone support.
- Risks/study notes: If the parent regmap is absent, probe defers; there is no range checking or additional sensor metadata; the scaling assumes the raw register is already in degrees C.

## `sources/bpf-next/drivers/hwmon/tc654.c`
- Purpose: hwmon and thermal-cooling driver for Microchip TC654/TC655 fan controllers, covering RPM, thresholds, pulse configuration, and PWM duty control.
- Important symbols: `struct tc654_data` caches all device registers; `tc654_update_client()` refreshes them once per second; `_set_pwm()` maps sysfs/thermal states into shutdown mode plus 16 hardware duty-cycle steps.
- Dependencies/integration: Uses SMBus byte data, registers hwmon sysfs groups, and optionally registers a thermal cooling device whose state 0 means shutdown and states 1-16 represent increasing PWM duty.
- Risks/study notes: PWM changes require two writes (`CONFIG` then `DUTY_CYCLE`) with no rollback if the second fails; fan speed display depends on the configured RPM resolution bit; only one PWM channel is exported even though there are two fan tach channels.

## `sources/bpf-next/drivers/hwmon/tc74.c`
- Purpose: minimal hwmon driver for the Microchip TC74 ambient temperature sensor.
- Important symbols: `struct tc74_data` caches the last whole-degree reading and next update time; `tc74_update_device()` first checks the config register ready bit before reading temperature.
- Dependencies/integration: Requires SMBus byte-data support, validates config reserved bits in probe, clears standby if necessary, and exposes only `temp1_input`.
- Risks/study notes: Reads can return `-EAGAIN` until conversion-ready; temperature resolution is integer degrees C; there is no auto-detection or limit/alarm support.

## `sources/bpf-next/drivers/hwmon/thmc50.c`
- Purpose: hwmon driver for THMC50 and ADM1022-compatible chips, exposing 2-3 temperature channels plus one analog fan-output PWM-style control.
- Important symbols: `thmc50_update_device()` reads live temps, min/max limits, critical limits, analog output, and alarm status, choosing between programmed critical registers and defaults; `thmc50_detect()` can enable ADM1022 temp3 mode based on the `adm1022_temp3` module parameter.
- Dependencies/integration: SMBus byte-data detection checks manufacturer/revision/config, probe initializes output/config state, and sysfs groups are expanded with a temp3 group only when ADM1022 second-remote mode is enabled.
- Risks/study notes: Detect path mutates hardware configuration for selected ADM1022 devices; the driver comment notes the mirror status register is unsuitable because it does not clear alarms; analog output writes also toggle the fan-off bit in config.

## `sources/bpf-next/drivers/hwmon/tmp102.c`
- Purpose: regmap-based TMP102 temperature driver with threshold programming, update-interval control, optional regulator enable, and suspend/resume support.
- Important symbols: Byte-swapped config-bit definitions are central; `tmp102_reg_to_mC()`/`tmp102_mC_to_reg()` convert the 13-bit left-adjusted format; probe saves `config_orig`, validates the register shape, forces selected config bits, and restores the original config on teardown.
- Dependencies/integration: Requires SMBus word transactions, optional `vcc` regulator, optional DT `label`, exposes `temp1_input`, `temp1_label`, `temp1_max`, `temp1_max_hyst`, and chip `update_interval`, and uses regmap cache with only the temperature register volatile.
- Risks/study notes: Reads return `-EAGAIN` until the first conversion completes after probe or resume; config validation is strict and rejects unexpected bit patterns; sample-time selection is done by writing CR bits through a reversed mapping table.

## `sources/bpf-next/drivers/hwmon/tmp103.c`
- Purpose: compact TMP103 hwmon driver exposing current temperature and min/max thresholds.
- Important symbols: `tmp103_reg_to_mc()` and `tmp103_mc_to_reg()` are simple 1°C-per-LSB conversions; probe writes a fixed config mask (`TMP103_CONFIG`) to select the desired operating mode.
- Dependencies/integration: Uses regmap over I2C, exposes one temp channel with input/min/max, and has simple suspend/resume hooks that switch the sensor in and out of shutdown by updating mode bits.
- Risks/study notes: No detection logic beyond device binding; only temperature threshold programming is supported; config programming is blunt and does not preserve unrelated writable bits outside the masked set.

## `sources/bpf-next/drivers/hwmon/tmp108.c`
- Purpose: shared hwmon driver for TI TMP108 and NXP P3T1035/P3T1085 parts, supporting both I2C and I3C transports.
- Important symbols: `struct tmp108_params` abstracts per-chip sample times and whether the config register is 8- or 16-bit; custom I2C/I3C regmap buses handle mixed-width config accesses; `tmp108_common_probe()` forces continuous comparator mode and preserves original config for restore.
- Dependencies/integration: Exposes temp input/min/max, min/max alarms, chip update interval, and optionally hysteresis controls when the config register is 16-bit; I3C matching uses manufacturer/part IDs while I2C matching uses device/OF tables.
- Risks/study notes: Hysteresis is encoded as coarse 0/1/2/4°C config states and applied relative to the programmed low/high thresholds; `ready_time` is only delayed when the device was previously in shutdown; transport-specific regmap helpers must stay aligned with the `config_reg_16bits` quirk.

## `sources/bpf-next/drivers/hwmon/tmp401.c`
- Purpose: family driver for TMP401/TMP411/TMP431/TMP432/TMP435 remote/local temperature monitors with dynamic channel capabilities.
- Important symbols: Custom regmap read/write paths normalize mixed SMBus byte/word register layouts and simulate TMP432-style per-status registers on older chips; `tmp401_data` builds hwmon channel config arrays at probe based on chip kind.
- Dependencies/integration: Detect validates manufacturer/device IDs and basic register sanity, init enables conversions and optional DT features (`ti,extended-range-enable`, `ti,n-factor`, `ti,beta-compensation`), and probe registers 2 or 3 temp channels plus chip controls like update interval and history reset on TMP411.
- Risks/study notes: The register map is highly variant-specific, especially for status/history and overlapping TMP411/TMP432 addresses; extended-range mode changes temperature encoding and allowable limits; DT tuning properties are explicitly rejected on unsupported variants.

## `sources/bpf-next/drivers/hwmon/tmp421.c`
- Purpose: hwmon driver for TMP421/TMP422/TMP423/TMP441/TMP442 parts, with 2-4 local/remote channels that can be individually labeled and enabled.
- Important symbols: `struct tmp421_channel` stores per-channel label, enable state, and raw temperature; `tmp421_enable_channels()` programs the `REN` bits in `CONFIG_REG_2`; DT child-node parsing can set labels and per-remote `ti,n-factor` values.
- Dependencies/integration: Detect checks manufacturer/device IDs and register sanity, probe derives the channel count from match data, optionally reads `channel` DT children, initializes the chip, and registers temp input/fault/enable plus optional labels.
- Risks/study notes: Channel enable is writable through hwmon and immediately reprograms hardware; update caching is time-based with no locking around read/write concurrency; fault reporting comes from status bits embedded in the low nibble of each temp register.
