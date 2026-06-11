## `sources/bpf-next/drivers/power/supply/ingenic-battery.c`
- Purpose: minimal `power_supply` battery driver for Ingenic JZ47xx SoCs; it reads a single IIO `"battery"` voltage channel and exposes health plus design/current voltage properties.
- Important symbols/config: `struct ingenic_battery` holds the IIO channel and `power_supply_battery_info`; `ingenic_battery_get_property()` maps voltage to `HEALTH`, `VOLTAGE_NOW`, and design min/max; `ingenic_battery_set_scale()` picks the smallest available `IIO_CHAN_INFO_SCALE` that still covers `voltage_max_design_uv`.
- Dependencies/integration: depends on IIO consumer APIs, device firmware battery info (`power_supply_get_battery_info()`), and DT match `"ingenic,jz4740-battery"`; registers one battery supply named `"jz-battery"`.
- Risks/study notes: `POWER_SUPPLY_PROP_HEALTH` compares `val->intval` against limits even if `iio_read_channel_processed_scale()` failed; scale selection only supports `IIO_AVAIL_LIST` + `IIO_VAL_FRACTIONAL_LOG2`; missing/invalid battery-info voltages abort probe.

## `sources/bpf-next/drivers/power/supply/intel_dc_ti_battery.c`
- Purpose: battery driver for the Intel Dollar Cove TI PMIC coulomb counter, paired with `adc-battery-helper` for voltage-based capacity estimation.
- Important symbols/config: `dc_ti_battery_get_voltage_and_current_now()` enables the PMIC coulomb counter, reads VBAT via IIO, then reads latched accumulator/sample-counter registers and applies EEPROM-derived `cc_gain` / `cc_offset` calibration; `dc_ti_battery_hw_init()` calibrates the PMIC and reads trim values from EEPROM banks.
- Dependencies/integration: uses parent `intel_soc_pmic->regmap`, one IIO `"VBAT"` channel, optional `"charged"` GPIO, ACPI quirk gating, a required `"monitored-battery"` firmware reference, and the shared `adc-battery-helper` property/mode logic; runtime PM ops are delegated to the helper.
- Risks/study notes: current calculation divides by `smpl_ctr` without a visible zero guard; EEPROM relock errors are ignored; the driver is intentionally suspended-state blind and relies on helper logic for capacity rather than integrating coulomb counts across suspend/off time.

## `sources/bpf-next/drivers/power/supply/ip5xxx_power.c`
- Purpose: combined battery/boost driver for Injoinic IP5xxx power-bank ICs, exposing one battery `power_supply` and one USB/boost `power_supply`.
- Important symbols/config: `struct ip5xxx` caches a large per-variant `regmap_field` layout; `ip5xxx_initialize()` reprograms wake/shutdown behavior after any bus error because the IC loses state in shutdown; `ip51xx_fields` and `ip5306_fields` describe incompatible register maps and scaling constants.
- Dependencies/integration: I2C + regmap-field heavy; DT match data selects the variant-specific field table; registers `"ip5xxx-battery"` and `"ip5xxx-boost"` supplies against the same firmware node.
- Risks/study notes: battery properties are advertised unconditionally, but some variants mark ADC/status fields unsupported, so queries can fail with `-EOPNOTSUPP`; setters do little bounds validation beyond coarse arithmetic; the re-init-on-error model is central to understanding failures on sleepy/shutdown-prone hardware.

## `sources/bpf-next/drivers/power/supply/ipaq_micro_battery.c`
- Purpose: battery/AC wrapper for the iPAQ Atmel micro companion; it polls the MFD message interface and republishes cached values through power-supply class devices.
- Important symbols/config: `micro_battery_work()` sends `MSG_BATTERY` and `MSG_THERMAL_SENSOR`, converts raw voltage to microvolts, caches flags/chemistry/temperature, and reschedules after `BATT_PERIOD`; `get_capacity()` maps only coarse status bits to `100/50/5/0`.
- Dependencies/integration: depends on parent `ipaq_micro` transport (`ipaq_micro_tx_msg_sync()`), a dedicated workqueue, and two registered supplies: `"main-battery"` and `"ac"`.
- Risks/study notes: message length/error handling is weak (`rx_len < 4` only logs and code still dereferences later bytes); `micro_batt_power` / `micro_ac_power` are global statics, so the implementation is not multi-instance friendly; battery status/capacity are very approximate and mostly flag-driven.

## `sources/bpf-next/drivers/power/supply/isp1704_charger.c`
- Purpose: ULPI/USB charger-detection driver for NXP ISP1704/1707 transceivers; it distinguishes plain USB, CDP, and DCP and exposes charger presence/current through `power_supply`.
- Important symbols/config: detection logic lives in `isp1704_charger_verify()`, `isp1704_charger_detect()`, and `isp1704_charger_type()` and works by manipulating ULPI OTG/function-control/vendor power-control registers; USB PHY events are handled asynchronously in `isp1704_charger_work()`.
- Dependencies/integration: requires a USB PHY, ULPI register access via `usb_phy_io_{read,write}()`, an `"nxp,enable"` GPIO, optional DT `"usb-phy"` phandle, and optionally a gadget instance whose pullups are disconnected/reconnected during detection.
- Risks/study notes: the driver deliberately interferes with gadget pullups and comments admit this can disrupt enumeration; `current_max` is populated as `500` / `1800`, which looks like mA while the property convention is typically microamps; a function-local static mutex serializes work across all instances, not just one device.

## `sources/bpf-next/drivers/power/supply/lego_ev3_battery.c`
- Purpose: battery telemetry driver for LEGO MINDSTORMS EV3, combining IIO voltage/current sensing with a GPIO-based rechargeable-pack selector.
- Important symbols/config: `lego_ev3_battery_get_property()` derives battery voltage from measured divider voltage plus transistor and shunt-drop corrections, exposes current, design limits, technology, and `SYSTEM` scope; `set_property()` allows a one-way override from unknown chemistry to `NiMH`.
- Dependencies/integration: depends on IIO `"voltage"` and `"current"` channels plus a `"rechargeable"` GPIO; DT match is `"lego,ev3-battery"`; registers one `"lego-ev3-battery"` supply.
- Risks/study notes: `v_max`/`v_min` values for Li-ion and alkaline packs are stored as `84000000`, `60000000`, `90000000`, etc., which are 10x larger than the comments imply if interpreted as microvolts; writable chemistry override is intentionally irreversible until reboot/reprobe.

## `sources/bpf-next/drivers/power/supply/lenovo_yoga_c630_battery.c`
- Purpose: Lenovo Yoga C630 EC-backed battery/adapter driver on the auxiliary bus, with dynamic battery property schema depending on whether the EC reports capacities in mA or mWh.
- Important symbols/config: `yoga_c630_psy_update_bat_info()` reads presence, unit mode, design/full capacities, and design voltage; `yoga_c630_psy_maybe_update_bat_status()` caches remaining capacity, voltage, current, and power for `LENOVO_EC_CACHE_TIME`; two battery descriptors (`*_mA` vs `*_mWh`) are swapped at runtime if the EC unit bit changes.
- Dependencies/integration: depends on `struct yoga_c630_ec` read helpers and event notifier registration, auxiliary device IDs from `lenovo-yoga-c630.h`, and registers separate `"yoga-c630-battery"` and `"yoga-c630-adapter"` supplies.
- Risks/study notes: the code sleeps between most EC reads to mirror DSDT timing; `VOLTAGE_MIN_DESIGN` is returned from `design_voltage` without the `*1000` scaling used for live voltage, so units deserve scrutiny; error handling in refresh/re-registration paths is thin and some unregister calls can occur on partially initialized state.

## `sources/bpf-next/drivers/power/supply/lp8727_charger.c`
- Purpose: charger-detection/charger-control driver for LP8727 USB switch + charger hardware, exposing separate AC/USB charger supplies plus a synthetic battery view.
- Important symbols/config: `lp8727_id_detection()` decodes accessory/charger type from interrupt status plus `STATUS1` charger-port bits and updates `devid`, USB switch routing, and chosen `chg_param`; `lp8727_charger_changed()` writes charger current/EOC settings into `LP8727_CHGCTRL2` based on the selected source profile.
- Dependencies/integration: I2C SMBus, optional platform data callbacks for battery presence/level/capacity/temp and per-source charging parameters, optional DT parsing of `debounce-ms` and child nodes with `charger-type`, and three registered supplies `"ac"`, `"usb"`, `"main_batt"`.
- Risks/study notes: several read paths ignore SMBus return codes; if platform data exists but callback pointers are NULL, battery properties can return success without initializing `val`; DT parsing assumes `charger-type` exists before calling `strcmp()`, which is brittle.

## `sources/bpf-next/drivers/power/supply/lp8788-charger.c`
- Purpose: LP8788 MFD charger/battery subdriver that combines charger register state, optional IIO ADC channels, IRQ fan-in through the parent irqdomain, and custom sysfs diagnostics.
- Important symbols/config: charger/battery properties come from `LP8788_CHG_STATUS`, `IDCIN`, `IBATT`, `VTERM`, and optional ADC channels; `lp8788_update_charger_params()` writes platform-specified charger register overrides; sysfs attributes expose decoded charger state and EOC timing/level.
- Dependencies/integration: depends on parent `struct lp8788`, parent irqdomain resources named `LP8788_CHG_IRQ` / `LP8788_PRSW_IRQ` / `LP8788_BATT_IRQ`, optional platform data with `max_vbatt_mv`, ADC channel names, charger event callback, and two power-supply registrations (`"charger"`, `"main_batt"`).
- Risks/study notes: many helper/sysfs paths read registers without checking errors; battery capacity is a linear VBAT-to-`max_vbatt_mv` estimate unless the charger is already in maintenance; sysfs state decoding assumes the register value indexes a valid description string.

## `sources/bpf-next/drivers/power/supply/lt3651-charger.c`
- Purpose: very small GPIO-backed charger status driver for LT3651-class chargers, exporting online/status/health only.
- Important symbols/config: `lt3651_charger_get_property()` interprets `acpr`, `fault`, and `chrg` GPIOs; `lt3651_charger_irq()` simply emits `power_supply_changed()` on GPIO edge-triggered interrupts.
- Dependencies/integration: platform driver using GPIO descriptors `"lltc,acpr"` plus optional `"lltc,fault"` and `"lltc,chrg"`; registers one `POWER_SUPPLY_TYPE_MAINS` device named from `pdev->dev.of_node->name`.
- Risks/study notes: probe assumes an OF node exists when assigning the power-supply name; semantics depend entirely on board-level GPIO polarity; if IRQs are unavailable the interface becomes poll-only via sysfs.

## `sources/bpf-next/drivers/power/supply/ltc2941-battery-gauge.c`
- Purpose: gas-gauge driver for LTC2941/2942/2943/2944, exposing charge counters, thresholds, voltage, current, and temperature with periodic change detection.
- Important symbols/config: `Qlsb` is computed from chip family, prescaler exponent, and `lltc,resistor-sense`; `ltc294x_reset()` programs monitor/scan mode and prescaler; writable properties are `CHARGE_FULL`, `CHARGE_EMPTY`, and `CHARGE_NOW`, implemented by temporarily shutting down the analog section when rewriting the accumulator.
- Dependencies/integration: raw I2C transfers/block writes, DT properties `lltc,resistor-sense` and optional `lltc,prescaler-exponent`, delayed work every `LTC294X_WORK_DELAY`, and family selection via I2C/OF IDs.
- Risks/study notes: the code comments allow negative sense resistance polarity, but the DT read path uses `of_property_read_u32()`, so encoding/sign expectations need care; several telemetry helpers keep computing values after a failed read and return the error only at the end; the work loop only notifies on raw charge-register changes.

## `sources/bpf-next/drivers/power/supply/ltc4162-l-charger.c`
- Purpose: regmap-based charger driver for LTC4162-L/F/S and LTC4015, exposing charger input state plus programmable charge/input limits and custom sysfs telemetry.
- Important symbols/config: per-chip behavior is abstracted by `struct ltc4162l_chip_info` for VBAT/VCHARGE/temperature scaling; chemistry and cell count are read from `LTC4162L_CHEM_CELLS_REG`; writable properties include max charge current/voltage, input current limit, and termination current; sysfs adds `charge_status`, `vbat`, `vbat_avg`, `ibat`, `force_telemetry`, and `arm_ship_mode`.
- Dependencies/integration: I2C SMBus word data + regmap, DT/I2C match data for chip variant, device properties `lltc,rsnsb-micro-ohms`, `lltc,rsnsi-micro-ohms`, optional `lltc,cell-count`, and SMBus alert handling via `.alert`.
- Risks/study notes: `get_property()` correctly uses chip-specific `get_vcharge`, but `set_property()` hard-codes `ltc4162l_set_vcharge()` instead of `chip_info->set_vcharge()`, which is a visible mismatch for `ltc4015`; several probe-time `regmap_write()` calls ignore failures; `POWER_SUPPLY_PROP_VOLTAGE_NOW` is wired to input voltage (`VIN`) because the exposed device is a charger supply, not a battery supply.

## `sources/bpf-next/drivers/power/supply/macsmc-power.c`
- Purpose: Apple Silicon SMC battery/AC driver exposing rich telemetry, charge-behavior controls, and critical-battery shutdown handling from Apple SMC keys.
- Important symbols/config: `macsmc_battery_get_status()` is a heuristic over many SMC keys (`CH0R`, `CHCE`, `CHCC`, `AC-i`, `BSFC`, `CHNC`, `CHSC`); battery and AC property lists are built dynamically based on key availability; charge behavior maps to legacy/modern inhibit-force-discharge keys (`CH0I`, `CH0C`, `CHTE`); `critical_work` can trigger `orderly_poweroff()` or `hw_protection_trigger()`.
- Dependencies/integration: depends on parent `apple_smc`, SMC key existence/read/write helpers, the SMC event notifier chain, and platform device `"macsmc-power"`; exposes up to two supplies: `"macsmc-battery"` and `"macsmc-ac"`.
- Risks/study notes: energy properties are approximations derived from a fixed nominal cell voltage constant because the SMC does not expose direct energy accumulators; probe resets several charger-control keys but ignores write failures; event decoding is explicitly heuristic/predicted rather than documented hardware ABI.

## `sources/bpf-next/drivers/power/supply/max14577_charger.c`
- Purpose: charger-status/configuration driver for Maxim MAX14577/MAX77836, programming charger registers from DT and exporting battery-style charging state.
- Important symbols/config: `max14577_charger_reg_init()` enables charger detection, charger operation, CV/EOC/fast-charge parameters, fast-charge timer, and OVP based on `struct max14577_charger_platform_data`; `maxim_get_charger_type()` normalizes MUIC `CHGTYP` values across the two chip families; sysfs attribute `fast_charge_timer` reads/writes `CHGCTRL1`.
- Dependencies/integration: child platform driver under the parent Max14577 MFD/regmap, DT-only parameter parsing (`maxim,constant-uvolt`, `maxim,fast-charge-uamp`, `maxim,eoc-uamp`, `maxim,ovp-uvolt`), and one `power_supply` named `"max14577-charger"`.
- Risks/study notes: despite the `pdata` field, probe effectively requires OF data; `POWER_SUPPLY_PROP_PRESENT` is hard-coded to 1 because the hardware does not report battery presence; sysfs file creation is manual rather than devm-managed.

## `sources/bpf-next/drivers/power/supply/max14656_charger_detector.c`
- Purpose: USB charger-detector driver for MAX14656/AL32, translating hardware charger classification into a `power_supply` type plus online state.
- Important symbols/config: `max14656_hw_init()` validates the vendor/revision, enables ADC + interrupting low-power mode, and unmasks charger-type interrupts; `max14656_irq_worker()` block-reads device/interrupt/status registers, updates `psy_desc.type`, and flips `online`.
- Dependencies/integration: SMBus byte/block access, an IRQ line, delayed work for debounce/settling, DT/I2C IDs for `"maxim,max14656"` / `"max14656"`, and one registered supply named `"max14656"`.
- Risks/study notes: the worker ignores the return code from the block read before using the buffer; charger subtype mapping intentionally collapses several Apple/special charger signatures into generic `USB` or `USB_DCP`; the descriptor type is mutated after registration, which is unusual but deliberate here.

## `sources/bpf-next/drivers/power/supply/max17040_battery.c`
- Purpose: fuel-gauge driver for the MAX17040 family, supporting multiple chip-specific VCELL scalings, optional low-SOC/SOC-change interrupts, optional temperature IIO input, and DT-tunable alert/RCOMP behavior.
- Important symbols/config: `max17040_family[]` captures per-chip reset values, VCELL conversion, alert support, and RCOMP width; DT properties include `maxim,double-soc`, `maxim,alert-low-soc-level`, and `maxim,rcomp`; when SOC-change IRQs are unavailable the driver falls back to periodic polling work.
- Dependencies/integration: I2C regmap with 16-bit big-endian registers, optional IIO `"temp"` channel, supplier linkage for `POWER_SUPPLY_PROP_STATUS` via `power_supply_get_property_from_supplier()`, and chip selection through I2C/OF match tables.
- Risks/study notes: several low-level getters ignore `regmap_read()` return values and still return computed data; the alert threshold encoding is inverted (`32 - level`); `quirk_double_soc` changes both SOC extraction and alert-threshold bounds, so it is central to board bring-up.
