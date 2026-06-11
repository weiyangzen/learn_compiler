## `sources/bpf-next/drivers/hwmon/tmp464.c`
- Purpose: hwmon I2C/regmap driver for TI `TMP464` and `TMP468` temperature sensors, exposing one local channel plus up to 8 remote channels.
- Important symbols: `struct tmp464_data` caches channel state, original config, cached remote-open fault bits, and update interval; register macros/tables (`TMP464_THERM_LIMIT[]`, `TMP464_TEMP_OFFSET_REG()`, `TMP464_N_FACTOR_REG()`) encode the chip’s sparse register map.
- Configuration/integration: `tmp464_detect()` validates manufacturer/device IDs and status register reserved bits; `tmp464_init_client()` unlocks the chip if necessary, stores/restores original config with devm actions, sets a default 500 ms conversion rate, and enables configured channels; DT child nodes named `channel` can set `reg`, `label`, `ti,n-factor`, and enabled/disabled state.
- Hwmon surface: `tmp464_read/write/is_visible()` expose update interval, input/max/crit/hysteresis/offset/enable/label/fault attributes, with conversion helpers `temp_from_reg()`, `temp_to_limit_reg()`, and `temp_to_offset_reg()`.
- Risks/study notes: `hwmon_temp_fault` intentionally caches `TMP464_REMOTE_OPEN_REG` for one measurement interval because the chip clears it on read; DT parsing happens after `tmp464_init_client()`, so DT-disabled channels update only the software view unless users later write `temp_enable`, leaving a likely software/hardware enable mismatch worth checking.

## `sources/bpf-next/drivers/hwmon/tmp513.c`
- Purpose: hwmon driver for TI `TMP512`/`TMP513` power monitors, combining temperature, bus voltage, shunt/bus current, and power reporting.
- Important symbols: `struct tmp51x_data` stores shunt config, PGA gain, bus range, per-remote-channel `nfactor`, shunt resistance, and computed `curr_lsb_ua` / `pwr_lsb_uw`; register-selection helpers `tmp51x_get_reg()` and `tmp51x_get_status_pos()` drive most read/write paths.
- Configuration/integration: `tmp51x_configure()` seeds defaults, then `tmp51x_read_properties()` can consume `shunt-resistor-micro-ohms`, `ti,bus-range-microvolt`, `ti,pga-gain`, and `ti,nfactor`; `tmp51x_calibrate()` programs `TMP51X_SHUNT_CALIBRATION` and derives scaling from the chosen shunt/PGA pair.
- Hwmon surface: standard hwmon ops expose up to 4 temp channels, one bus-voltage channel, two current channels, and one power channel; current/power visibility is suppressed when `shunt_uohms == 0`.
- Risks/study notes: property parsing is gated by `dev->of_node`, even though the code uses generic `device_property_*` APIs, so non-DT firmware nodes would silently fall back to defaults; hysteresis shares register space with n-factor, so writes correctly use `regmap_update_bits()` instead of raw writes.

## `sources/bpf-next/drivers/hwmon/tps23861.c`
- Purpose: hwmon/debugfs driver for the TI `TPS23861` PoE PSE, exposing die temperature, per-port current/voltage, input voltage, and simple port enable control.
- Important symbols: `struct tps23861_data` holds the `regmap`, current-shunt selection, and client pointer; conversion constants (`TEMPERATURE_LSB`, `VOLTAGE_LSB`, `CURRENT_LSB_250/255`, `RESISTANCE_LSB*`) translate raw 14-bit fields to hwmon units.
- Configuration/integration: probe reads optional DT property `shunt-resistor-micro-ohms`, flips `TPS23861_CURRENT_SHUNT_MASK` accordingly, registers hwmon channels, and creates a `debugfs` file `port_status`.
- Hwmon/debug surface: `tps23861_read()` serves one temp input, 5 voltage inputs (`Port1..4` plus `Input`), and 4 current inputs; `hwmon_in_enable` writes trigger `tps23861_port_enable()` / `tps23861_port_disable()` commands; debugfs prints operating mode, detection/class status, PoE+ state, and measured resistance per port.
- Risks/study notes: `tps23861_port_resistance()` and the debugfs status path ignore regmap read errors; current scaling only distinguishes the default shunt value from “everything else,” so arbitrary shunt values are not really calibrated, only switched between the two hard-coded LSB constants.

## `sources/bpf-next/drivers/hwmon/tsc1641.c`
- Purpose: modern hwmon/regmap driver for the ST `TSC1641` power monitor, exposing load voltage, bidirectional current, power, temperature, alert thresholds, and update interval.
- Important symbols: `struct tsc1641_data` stores effective shunt resistance and derived `current_lsb_ua`; `tsc1641_conv_times[]` plus `tsc1641_reg_to_upd_interval()` / `tsc1641_upd_interval_to_reg()` map between CONFIG conversion-time bits and hwmon’s millisecond update interval.
- Configuration/integration: probe builds a regmap with explicit writable/volatile filters, `tsc1641_init()` programs default config/mask, applies `shunt-resistor-micro-ohms`, and optionally sets alert polarity from `st,alert-polarity-active-high`; an extra sysfs attribute group exposes live `shunt_resistor`.
- Hwmon surface: chip/in/curr/power/temp read/write handlers convert raw registers, expose min/max thresholds and alarm flags, and return `-ENODATA` when voltage/current/temperature results are known-invalid by saturation or disabled-temp conditions.
- Risks/study notes: changing `shunt_resistor` at runtime recalculates scaling and rewrites the hardware shunt register, so userspace reads before/after are not directly comparable; update interval is rounded to whole milliseconds, so the chip’s sub-millisecond conversion options are intentionally collapsed.

## `sources/bpf-next/drivers/hwmon/ultra45_env.c`
- Purpose: legacy platform hwmon driver for the Ultra45 PIC16F747 environmental monitor, using indirect MMIO access to expose fans, temperatures, status bits, firmware version, and a name string.
- Important symbols: `struct env` contains the MMIO base, spinlock, and hwmon device; `env_read()` / `env_write()` serialize indirect register access through `REG_ADDR` and `REG_DATA`.
- Configuration/integration: `env_probe()` maps the PIC register block from OF resources, creates a custom sysfs group, and registers a hwmon device for compatible `SUNW,ebus-pic16f747-env`.
- Data model: fan registers encode only the high byte of a period counter and are converted through `FAN_PERIOD_TO_RPM`; temperatures are raw signed bytes offset by `64`; status bits come directly from `REG_STAT`.
- Risks/study notes: despite `REG_STAT_BUSY`, `REG_STAT_STALE`, and `REG_STAT_FAULT` definitions, the driver never waits for fresh data or checks fault/busy conditions before reads and writes; the interface is fully legacy/manual sysfs, not the modern `hwmon_ops` model.

## `sources/bpf-next/drivers/hwmon/vexpress-hwmon.c`
- Purpose: thin hwmon wrapper for Versatile Express sensor config blocks, translating simple regmap-backed values into standard sysfs attributes.
- Important symbols: `struct vexpress_hwmon_type` binds an OF compatible string to a sensor name and attribute-group set; `vexpress_hwmon_u32_show()` and `vexpress_hwmon_u64_show()` read one or two config registers and divide by a per-attribute scale stored in `sensor_dev_attr.index`.
- Configuration/integration: `of_device_get_match_data()` selects one of the `volt`, `amp`, `temp`, `power`, or `energy` layouts; `devm_regmap_init_vexpress_config()` provides the backing register map; label visibility is conditional on a DT `label` property.
- Build/config notes: the `arm,vexpress-volt` node is compiled out when `CONFIG_REGULATOR_VEXPRESS` is enabled, avoiding overlap with the regulator driver.
- Risks/study notes: energy reads are split across two 32-bit registers with no visible latching, so a counter rollover between low/high reads could tear the reported 64-bit value.

## `sources/bpf-next/drivers/hwmon/via-cputemp.c`
- Purpose: per-CPU hwmon driver for VIA/Centaur processors, reading temperature and optional VID directly from model-specific registers.
- Important symbols: `struct via_cputemp_data` records the CPU id, selected temperature/VID MSRs, and VRM version; `temp_show()` and `cpu0_vid_show()` use `rdmsr_safe_on_cpu()` to fetch live values from the target core.
- Configuration/integration: `via_cputemp_init()` first matches supported CPU family/models, registers a platform driver, then uses `cpuhp_setup_state()` to create one platform device per online CPU; `via_cputemp_probe()` chooses the correct MSR addresses by family/model.
- Sysfs surface: each CPU gets `name`, `temp1_label`, `temp1_input`, and optionally `cpu0_vid` if the model exposes a VID MSR and `vid_which_vrm()` returns a valid VRM encoding.
- Risks/study notes: the driver treats the low 24 bits of the temperature MSR as a direct millidegree value with no extra interpretation visible here; hotplug bookkeeping is manual through a global `pdev_list`, so lifetime and cleanup logic matter when studying races.

## `sources/bpf-next/drivers/hwmon/via686a.c`
- Purpose: legacy hwmon driver for the VIA VT82C686A/B southbridge’s embedded LM78-like monitor, reached indirectly through PCI setup plus ISA I/O.
- Important symbols: `struct via686a_data` caches voltages, temps, fans, fan divisors, and alarm bits; conversion helpers are substantial, especially the temperature LUT/interpolation path (`temp_lut[]`, `via_lut[]`, `TEMP_FROM_REG10()`).
- Configuration/integration: PCI probe can optionally force/enable the sensor base address with `force_addr`, then registers a platform driver/device pair on the ISA window; the PCI probe intentionally returns `-ENODEV` afterward so other PCI drivers can still bind the southbridge.
- Sysfs surface: entirely manual, exposing voltage inputs with min/max, three temperatures with limits/hysteresis, two fans with divisors, aggregate/per-channel alarms, and `name`.
- Risks/study notes: only one device is supported (`pdev` and `s_bridge` are global singletons); the mixed PCI/platform pattern and “return failure on successful probe” behavior are intentional but non-obvious and easy to misread during code study.

## `sources/bpf-next/drivers/hwmon/vt1211.c`
- Purpose: legacy Super-I/O hwmon driver for the VIA `VT1211`, including configurable universal channels, fans, PWM/SmartGuardian control, VID/VRM, and alarms.
- Important symbols: `struct vt1211_data` tracks the cached register set plus channel-mode information from `uch_config`; `ISVOLT()` / `ISTEMP()` decide whether each universal channel is exposed as voltage or temperature.
- Configuration/integration: module init scans Super-I/O config ports `0x2e` and `0x4e`, validates module parameters `uch_config`, `int_mode`, and `force_id`, registers a platform driver, and adds a single platform device at the discovered I/O base.
- Sysfs surface: created manually with large `sensor_device_attribute_2` tables; beyond in/temp/fan it exposes PWM enable/frequency/auto-channel selection and auto-point temperature/PWM tables, plus `vrm`, `cpu0_vid`, `name`, and `alarms`.
- Risks/study notes: temp channels are heterogeneous by design, with only `temp1`/`temp2` representing direct temperatures while `temp3`-`temp7` are thermistor-derived voltages that expect board-specific userspace interpretation; the code is feature-rich but uses legacy one-off sysfs creation and a global singleton device.

## `sources/bpf-next/drivers/hwmon/vt8231.c`
- Purpose: legacy hwmon driver for VIA `VT8231` southbridge sensors, again using PCI discovery to publish a platform/ISA monitoring device.
- Important symbols: `struct vt8231_data` caches voltages, 10-bit temperatures, fan speeds/divisors, alarms, and `uch_config`; `ISTEMP()` / `ISVOLT()` decode the channel multiplexing chosen by firmware.
- Configuration/integration: PCI probe can force the base address, enables the monitoring block if needed, registers a platform driver/device, and then intentionally returns `-ENODEV` so the PCI function remains available to other drivers; probe later builds sysfs groups conditionally from the read `VT8231_REG_UCH_CONFIG`.
- Measurement model: `temp1` is handled as a CPU diode temperature, while `temp2`-`temp6` come from thermistor-style inputs with VIA-specific scaling; `temp` low bits are reconstructed from `VT8231_REG_TEMP_LOW01/25` for 10-bit resolution.
- Risks/study notes: comments explicitly warn that most non-diode temp values are not real board-independent temperatures and may need `sensors.conf` calibration; like other older VIA drivers, this one is singleton/global and uses manual sysfs rather than hwmon channel ops.

## `sources/bpf-next/drivers/hwmon/w83627ehf.c`
- Purpose: large multi-chip hwmon driver for Winbond/Nuvoton Super-I/O parts (`w83627ehf/dhg/uhg`, `w83667hg*`), covering voltages, fans, temperatures, intrusion, VID, and advanced SmartFan control.
- Important symbols: `struct w83627ehf_data` is the central cache and capability map; banked register access is handled by `w83627ehf_set_bank()` plus `read/write_value()`, while chip-family differences are encoded through `enum kinds`, per-chip temp-source logic, `has_fan`, `pwm_num`, and scaling tables.
- Configuration/integration: module init probes Super-I/O ports `0x2e/0x4e`, finds the hwmon logical device, checks ACPI conflicts, then uses `platform_create_bundle()` to bind a platform driver plus copied `w83627ehf_sio_data`; probe derives channel presence/labels dynamically from chip registers before registering a modern hwmon device with extra attribute groups.
- Hwmon surface: standard `hwmon_ops` expose `in`, `fan`, `temp`, `pwm`, and `intrusion` channels, while a side group adds non-standard SmartFan controls such as `pwm*_target`, `pwm*_tolerance`, start/stop/max/step outputs, stop time, and optional `cpu0_vid`.
- Risks/study notes: capability detection is highly register- and chip-specific, so channel presence and labels are runtime-dependent rather than fixed; reads can auto-increase fan divisors as a side effect when counts saturate; `w83627ehf_do_read_pwm()` returns `pwm_enable` for both `hwmon_pwm_enable` and `hwmon_pwm_mode`, which looks like a likely readback bug worth verifying first.
