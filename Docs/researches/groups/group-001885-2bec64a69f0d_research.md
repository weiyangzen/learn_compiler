## `sources/bpf-next/drivers/hwmon/ibmaem.c`
- Purpose: IPMI-backed `hwmon` driver for IBM Active Energy Manager, exposing energy, derived power, temperatures, and AEM2 power-cap registers; it probes both AEM1 and AEM2 firmware instances behind each BMC.
- Important symbols/config: IPMI netfn/cmd set (`AEM_NETFN`, `AEM_FIND_FW_CMD`, `AEM_ELEMENT_CMD`, `AEM_FW_INSTANCE_CMD`); per-device state in `struct aem_data`; sensor templates in `aem1_ro_sensors`/`aem2_ro_sensors`; `power_period[]` controls the sleep window used by `aem_show_power()`.
- Dependencies/integration: integrates with the IPMI watcher API (`ipmi_smi_watcher_register`), creates one platform child and one hwmon device per discovered AEM instance, and publishes custom sysfs files via `device_create_file()`.
- Risks/study notes: `update_aem1_sensors()`/`update_aem2_sensors()` never set `last_updated` or `valid`, so refresh caching is effectively disabled; request paths do not check `aem_send_message()` return values; completions are initialized once but never visibly reinitialized before each transaction; sensor reads silently ignore per-read failures, so exported values may be stale or partial.

## `sources/bpf-next/drivers/hwmon/ibmpex.c`
- Purpose: IPMI hwmon driver for IBM PowerExecutive sensors, discovering BMC-exposed power and temperature sensors and exporting current/low/high readings plus a reset hook for high/low history.
- Important symbols/config: protocol opcodes (`PEX_GET_VERSION`, `PEX_GET_SENSOR_COUNT`, `PEX_GET_SENSOR_NAME`, `PEX_GET_SENSOR_DATA`); sensor typing is inferred by ASCII signatures (`"pwr"`/`"tem"` and `"AC"` for watt scaling); `struct ibmpex_sensor_data` holds `values[3]` and dynamically created sysfs attrs.
- Dependencies/integration: attaches directly to the BMC device discovered by the IPMI SMI watcher, registers that BMC as a hwmon device, and creates files like `tempX_input[_lowest|_highest]` or `powerX_average[...]`.
- Risks/study notes: waits use `wait_for_completion()` with no timeout, so a lost IPMI response can block indefinitely; like `ibmaem`, the completion is only initialized once in the visible code; `ibmpex_find_sensors()` continues past name-query failures, so exported sensor numbering depends on successful probes, not raw sensor IDs.

## `sources/bpf-next/drivers/hwmon/ibmpowernv.c`
- Purpose: PowerNV platform hwmon driver that synthesizes hwmon attributes from OPAL firmware sensor nodes in the device tree, covering fans, temps, voltages, currents, power, and energy.
- Important symbols/config: sensor taxonomy comes from `enum sensors`, `legacy_compatibles[]`, and `sensor_groups[]`; `show_sensor()` reads via `opal_get_sensor_data_u64()` and rescales temp/power; group enablement is modeled by `struct sensor_group_data` and per-group `enable` sysfs files.
- Dependencies/integration: heavily DT/firmware-driven; it walks `/ibm,opal/sensors` and optional `ibm,opal-sensor-group` nodes, translates OPAL naming into hwmon naming, then registers one hwmon device with dynamically built attribute groups.
- Risks/study notes: `sensor_groups[]` is global mutable state, with `attr_count`/`hwmon_index` updated during probe, so multi-device reentrancy is worth checking; newer DTs fall back to generic `"input"` naming when OPAL-style node names are absent; group lookup is an O(n²) DT walk and ties runtime availability to firmware grouping semantics.

## `sources/bpf-next/drivers/hwmon/iio_hwmon.c`
- Purpose: bridge driver that republishes IIO consumer channels as hwmon attributes, mainly for simple platform compositions.
- Important symbols/config: `struct iio_hwmon_state` stores acquired channels and built attribute arrays; supported channel types are limited to voltage, temperature, current, power, and relative humidity; power gets an explicit mW->uW scale via `iio_read_channel_processed_scale(..., 1000)`.
- Dependencies/integration: depends on the IIO consumer API (`devm_iio_channel_get_all`, `iio_get_channel_type`, `iio_read_channel_processed*`) and registers a single hwmon device with one `*_input` plus optional `*_label` per channel.
- Risks/study notes: probe fails outright on any unsupported IIO channel type; units are assumed to already match hwmon conventions except for power, and the file comment explicitly calls that out as something that must be validated for new channel types.

## `sources/bpf-next/drivers/hwmon/ina209.c`
- Purpose: classic SMBus hwmon driver for INA209, exporting shunt/bus voltage, current, power, programmable warnings/limits, peak-history reset, alarms, and update interval.
- Important symbols/config: full chip register map is cached in `regs[]`; conversion helpers are centralized in `ina209_from_reg()`/`ina209_to_reg()`; init writes `INA209_CONFIG_DEFAULT` and calibrates current LSB to 1 mA, optionally using DT `shunt-resistor`.
- Dependencies/integration: pure I2C/SMBus word transactions with a static sysfs attribute group; probe registers hwmon and remove restores original configuration/calibration.
- Risks/study notes: several write paths ignore SMBus write return codes (`interval_store`, history reset, value store, restore/init helpers), so userspace may see success even if hardware writes fail; cache refresh reads every register on each update cycle, which is simple but chatty.

## `sources/bpf-next/drivers/hwmon/ina238.c`
- Purpose: multi-chip hwmon driver for INA228/237/238/700/780 and Silergy SQ52206, including voltage/current/power/temp and optional power-peak and 64-bit energy reporting.
- Important symbols/config: feature matrix is encoded in `struct ina238_config`; raw access mixes regmap for 16-bit registers with bespoke 24-bit and 40-bit SMBus block reads; probe derives `current_lsb`, `power_lsb`, `energy_lsb`, shunt gain, and alert polarity from device properties.
- Dependencies/integration: I2C + regmap based; exported hwmon surface is gated by `ina238_is_visible()` so energy and `power*_input_highest` only appear on supporting chips.
- Risks/study notes: 20-bit paths deserve close review, especially `ina228_read_voltage()` using `INA238_CURRENT` for channel 0 rather than the shunt-voltage register; scaling differs per chip and per ADC range, so mistakes here become systematic unit bugs; the driver requires block-read-capable adapters for 24/40-bit accesses.

## `sources/bpf-next/drivers/hwmon/ina2xx.c`
- Purpose: shared hwmon driver for INA219/226/234/260 and SY24655-compatible monitors, with configurable shunt resistor handling, alert limits, optional update interval, and SY24655 average-power support.
- Important symbols/config: chip behavior is table-driven via `struct ina2xx_config`; `ina2xx_set_shunt()` fixes `current_lsb_uA * rshunt` so calibration stays stable; `ina2xx_read_init()` includes a reinitialization path if calibration appears lost after reset/power-cycle.
- Dependencies/integration: uses regmap with Maple caching, optional `vs` regulator enable, hwmon-with-info callbacks, and an extra sysfs group exposing `shunt_resistor` for external-shunt parts.
- Risks/study notes: alert programming is single-function-at-a-time in practice because `ina226_alert_limit_write()` clears all alert-config bits before enabling one mask; current readings intentionally derive from shunt-voltage semantics rather than trusting the current register; SY24655 power averaging depends on a custom 48-bit block read path outside regmap.

## `sources/bpf-next/drivers/hwmon/ina3221.c`
- Purpose: hwmon driver for the 3-channel INA3221, exposing bus voltage, shunt voltage, per-channel current, current limits/alarms, sampling controls, optional single-shot mode, and a computed summation channel.
- Important symbols/config: `struct ina3221_input` stores per-channel label/shunt/disconnect/summation flags; conversion/update timing comes from `ina3221_conv_time[]` and `ina3221_avg_samples[]`; summation support depends on `ina3221_summation_shunt_resistor()`.
- Dependencies/integration: regmap-backed I2C driver with runtime PM; DT child nodes provide channel metadata (`reg`, `label`, `shunt-resistor-micro-ohms`, `ti,summation-disable`), and debugfs exposes `in%d_summation_disable`.
- Risks/study notes: enable/disable is tied to PM runtime refcounts, so channel state bugs can become suspend/resume bugs; current-sum exposure disappears unless participating channels share the same shunt value; single-shot reads rewrite `INA3221_CONFIG` before polling CVRF, so timing behavior matters for consumers that read frequently.

## `sources/bpf-next/drivers/hwmon/intel-m10-bmc-hwmon.c`
- Purpose: generic hwmon frontend for Intel MAX10 BMC telemetry, with board-specific sensor tables for N3000, D5005, N5010, and N6000 accelerators.
- Important symbols/config: each `m10bmc_sdata` row maps BMC register offsets for input/max/crit/hyst/min plus a multiplier and label; `m10bmc_hwmon_board_data` ties those tables to large `HWMON_CHANNEL_INFO` layouts; `do_sensor_read()` treats `0xdeadbeef` as invalid sensor data.
- Dependencies/integration: platform driver layered on top of the `intel_m10bmc` MFD core, using `m10bmc_sys_read()` to fetch telemetry and `devm_hwmon_device_register_with_info()` to surface it.
- Risks/study notes: almost all behavior is declarative in the tables, so correctness depends on offset/multiplier accuracy; ops are read-only even where max/crit/min registers exist; zero register offsets are used as “attribute unsupported” sentinels, so the hwmon layout and tables must stay perfectly aligned.

## `sources/bpf-next/drivers/hwmon/isl28022.c`
- Purpose: hwmon driver for Renesas ISL28022, exporting bus voltage, shunt voltage, current, and power with configuration driven entirely from device properties.
- Important symbols/config: properties `shunt-resistor-micro-ohms`, `renesas,shunt-range-microvolt`, and `renesas,average-samples` determine `shunt`, gain, and ADC averaging; `isl28022_config()` hardcodes continuous shunt+bus mode, 60 V range, 15-bit ADC, and calibrates from gain.
- Dependencies/integration: I2C + regmap with big-endian register formatting; hwmon exports are read-only, and a debugfs file `shunt_voltage` gives raw shunt voltage in microvolts.
- Risks/study notes: the visible driver struct lacks an `.of_match_table` hookup even though an OF match table is defined, so DT-only matching needs verification; `isl28022_is_volatile_reg()` always returns `true`, making cache policy effectively moot; this implementation intentionally supports a narrow operating subset rather than the full chip feature set.
