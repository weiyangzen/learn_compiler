## `sources/bpf-next/drivers/power/supply/bq25890_charger.c`
- Purpose: I2C/regmap charger driver for TI `BQ25890/BQ25892/BQ25895/BQ25896`, exposing a USB power-supply, optional OTG/VSYS regulators, IRQ-driven state updates, and optional Pump Express voltage boosting.
- Important symbols/config: `enum bq25890_fields` plus `bq25890_reg_fields[]` define bitfield access; `bq25890_tables[]` converts engineering units to register indices; `struct bq25890_device` carries regmap fields, cached state, USB notifier/work, Pump Express work, and firmware-derived init data.
- Configuration surface: DT/firmware properties include required `ti,*` charging limits and optional `linux,secondary-charger-name`, `linux,pump-express-vbus-max`, `linux,iinlim-percentage`, `linux,skip-reset`, `linux,read-back-settings`, `ti,use-ilim-pin`, `ti,boost-low-freq`.
- Dependencies/integration: Linux `power_supply`, `regmap_field`, `regulator`, `usb_phy`, GPIO IRQ, OF/ACPI matching; integrates with a secondary charger power-supply by forcing it into Hi-Z during OTG/Pump Express sequences.
- Risks/study notes: one field map serves multiple chip revisions, so reserved/variant-only bits are handled by convention rather than per-variant masking; `bq25890_tspct_tbl[]` contains a suspicious `-10` entry between `-90` and `-120`; ADC conversion polling in `bq25890_update_state()` ignores poll errors; some property logic reads `bq->state` after copying a local snapshot, so minor lockless staleness is possible.

## `sources/bpf-next/drivers/power/supply/bq25980_charger.c`
- Purpose: charger driver for `BQ25980/BQ25975/BQ25960` charge-pump devices, exporting one charger power-supply and one battery-view power-supply.
- Important symbols/config: `struct bq25980_chip_info` holds per-variant limit tables and `regmap_config`; `struct bq25980_state` tracks protection/online/bypass/ADC state; helper setters/getters translate BUS OCP/OVP and BAT OCP/OVP between raw register codes and power-supply properties.
- Configuration surface: DT properties `ti,watchdog-timeout-ms`, `ti,sc-ovp-limit-microvolt`, `ti,sc-ocp-limit-microamp`, `ti,bypass-ovp-limit-microvolt`, `ti,bypass-ocp-limit-microamp`, and `ti,bypass-enable`; battery limits also come from `power_supply_get_battery_info()`.
- Dependencies/integration: `regmap`, the local header constants, Linux power-supply core, optional IRQ, and I2C ID-based variant selection.
- Risks/study notes: setters mutate shared state such as `state.bypass`/`state.ce` without locking while IRQ/get paths also use that state; `bq25980_set_input_curr_lim()` clamps to `busocp_sc_max` when `state.bypass` is true and to `busocp_byp_max` otherwise, which looks naming-inverted; `bq25980_power_supply_init()` collapses registration failures to `-EINVAL`, hiding real causes; the driver maps writable `STATUS` to charge-enable and `CHARGE_TYPE` to bypass mode, so the ABI is policy-oriented rather than purely descriptive.

## `sources/bpf-next/drivers/power/supply/bq25980_charger.h`
- Purpose: register/bitfield ABI header for the `bq25980_charger.c` driver family.
- Important symbols/config: register addresses `BQ25980_BATOVP`..`BQ25980_CHRGR_CTRL_6`; per-variant electrical constants for BUS OCP/OVP and BAT OVP/OCP; masks such as `BQ25980_BATOCP_MASK`, `BQ25980_EN_BYPASS`, `BQ25980_CHG_EN`, `BQ25980_EN_HIZ`, watchdog constants, and ADC scaling constants.
- Dependencies/integration: consumed directly by the C driver for regmap defaults, property conversions, and status decoding; effectively the visible hardware contract for these supported chips.
- Study notes: the file encodes variant differences entirely as macros rather than structs/enums, so correctness depends on selecting the matching `chip_info` entry in the C file.
- Risks: odd-looking constants such as `BQ25980_ENABLE_HIZ = 0xff` are safe only because callers also pass a bitmask to `regmap_update_bits()`; mistakes in min/max pairing would silently alter safety limits.

## `sources/bpf-next/drivers/power/supply/bq27xxx_battery.c`
- Purpose: common core for many TI BQ27xxx fuel gauges, abstracting chip register maps, property sets, data-memory programming, caching, polling, and PM behavior behind transport-specific bus callbacks.
- Important symbols/config: `enum bq27xxx_reg_index` and the large per-chip `*_regs[]` tables define register layouts; per-chip `*_props[]` arrays define exported power-supply properties; `bq27xxx_chip_data[]` bundles register map, option bits, unseal key, data-memory definitions, and property list for each chip type.
- Data-memory support: `struct bq27xxx_dm_reg`, `bq27xxx_dm_buf`, and helpers implement guarded read/modify/write of battery data memory such as design capacity, design energy, and terminate voltage, with optional `CFGUPDATE`/soft-reset sequencing.
- Dependencies/integration: expects `struct bq27xxx_device_info` and bus ops from `<linux/power/bq27xxx_battery.h>`; exports `bq27xxx_battery_setup()`, `bq27xxx_battery_update()`, `bq27xxx_battery_teardown()`, and PM ops for transport drivers.
- Risks/study notes: many DM tables are explicitly `NULL` or “not yet tested”, so runtime configurability is intentionally partial; the code warns if `energy_full_design_uwh` differs from `charge_full_design_uah`, which is dimensionally suspicious and may be noisy; comments explicitly warn that verifying DM checksum after write can corrupt some chips; property freshness depends on cached polling plus opportunistic refresh inside `get_property()`.

## `sources/bpf-next/drivers/power/supply/bq27xxx_battery_hdq.c`
- Purpose: HDQ/1-wire transport glue for the common BQ27xxx core, specifically for `BQ27000`-style devices.
- Important symbols/config: module parameter `F_ID` optionally overrides the W1 family ID; `bq27xxx_battery_hdq_read()` handles single-byte and stable two-byte reads by rereading the high byte until it stops changing.
- Dependencies/integration: Linux `w1` family registration, `struct w1_slave`, and the common core’s `bq27xxx_battery_setup()/teardown()`.
- Integration role: `add_slave` allocates a `bq27xxx_device_info`, hardcodes `chip = BQ27000`, installs only a `read` callback, and registers the shared battery power-supply.
- Risks/study notes: no write or bulk-read/write transport hooks are provided, so core features that need them are unavailable on HDQ; 16-bit reads only retry three times before `-EIO`, making bus instability surface directly as battery-read failures.

## `sources/bpf-next/drivers/power/supply/bq27xxx_battery_i2c.c`
- Purpose: I2C transport driver for the common BQ27xxx core, covering a large matrix of TI gauges via ID and OF match tables.
- Important symbols/config: `battery_id` IDA gives unique names like `<chip>-<n>`; bus ops implement 8/16-bit reads and writes plus bulk transfers; optional threaded IRQ directly triggers `bq27xxx_battery_update()`.
- Dependencies/integration: raw `i2c_transfer`, SMBus block reads, the shared `bq27xxx_battery_*` core functions, and exported PM ops from the core file.
- Integration role: probe allocates a transport `bq27xxx_device_info`, wires bus callbacks, calls `bq27xxx_battery_setup()`, schedules an extra delayed poll, and optionally attaches an IRQ.
- Risks/study notes: read path retries `-EBUSY` up to three times but write paths do not; IRQ registration is manual (`request_threaded_irq`) rather than devm-managed, so remove-path correctness matters; the driver depends on the common core for almost all policy and chip differentiation.

## `sources/bpf-next/drivers/power/supply/chagall-battery.c`
- Purpose: simple I2C EC battery/LED driver for Pegatron Chagall hardware, exposing one battery power-supply plus two LED class devices.
- Important symbols/config: fixed EC register map for status, voltage, current, capacity, temperature, and charging limits; `chagall_battery_prop_offs[]` maps power-supply properties to 16-bit register offsets; 5-second polling via `CHAGALL_BATTERY_DATA_REFRESH`.
- Dependencies/integration: `regmap_i2c`, power-supply core, LED classdevs, devm delayed work, and OF match `pegatron,chagall-ec`.
- Integration role: probe registers the battery supply, amber/white LEDs with default triggers, then periodically polls battery status and emits `power_supply_changed()` on status transitions.
- Risks/study notes: `PRESENT` is hardcoded to `1`; polling only notifies on status changes, not on gradual voltage/capacity changes; `regmap_bulk_read(..., val, 2)` fills two bytes of a `u32` and relies on local layout rather than explicit `le16` decoding.

## `sources/bpf-next/drivers/power/supply/charger-manager.c`
- Purpose: policy layer that synthesizes a battery power-supply from existing charger/fuel-gauge supplies, manages charger regulators, and keeps charging safe across runtime and suspend.
- Important symbols/config: `charger_desc`-driven configuration, global monitor/poll/alarm state, extcon cable mapping table, and synthetic power-supply descriptor `psy_default`; DT parsing consumes `cm-*` properties for supply names, polling mode/interval, full-charge thresholds, thermal policy, charge-duration limits, regulator list, and per-cable extcon/current-limit data.
- Dependencies/integration: runtime lookups of other `power_supply` devices by name, regulator consumers, extcon notifiers, optional thermal zones, RTC alarmtimer, platform driver registration, and a custom workqueue.
- Behavior: `cm_monitor()` derives target status from external power, temperature, full-charge heuristics, and elapsed charging/discharging time, then enables/disables regulators and updates the synthetic battery status; suspend path can replace polling with a wake alarm.
- Risks/study notes: the design is name-coupled and repeatedly calls `power_supply_get_by_name()`, so missing/renamed supplies break policy at runtime; `cm_get_battery_temperature_by_psy()` type-puns an `int *` as `union power_supply_propval *`; forced regulator disable in emergency paths is intentionally invasive and can override external users; the synthetic power-supply’s optional properties depend on what the referenced fuel gauge happens to support.

## `sources/bpf-next/drivers/power/supply/collie_battery.c`
- Purpose: board-specific battery/charging driver for Sharp Collie devices using UCB1x00 ADC channels and GPIO-controlled charging.
- Important symbols/config: `struct collie_bat` models per-pack state and ADC wiring; global `collie_bat_main` and `collie_bat_bu` instances represent main and backup batteries; `collie_read_bat()` and `collie_read_temp()` power measurement rails, sample the UCB ADC, and convert to engineering units.
- Dependencies/integration: `ucb1x00` MFD/ADC, machine-specific GPIO names, power-supply core, machine check `machine_is_collie()`, and an IRQ on the “main battery full” GPIO.
- Integration role: probe acquires board GPIOs, registers two battery supplies, schedules work on GPIO and external-power changes, and updates charger enable/full/discharging state in `collie_bat_update()`.
- Risks/study notes: driver state is singleton/global and tightly bound to one machine; each measurement path sleeps and toggles hardware rails, so reads are comparatively expensive; absent batteries return `-ENODEV` for most properties; charger/full logic is heuristic and based on external supply plus one full GPIO rather than a dedicated fuel gauge.

## `sources/bpf-next/drivers/power/supply/cpcap-battery.c`
- Purpose: CPCAP PMIC battery driver using IIO voltage/current/temperature channels plus the PMIC coulomb counter to expose battery state and limited writable charging parameters.
- Important symbols/config: `struct cpcap_battery_config` presets for known battery IDs, `struct cpcap_coulomb_counter_data`, rolling `state[]` snapshots, `cc_lsb` scaling, and IRQ descriptors mapping named platform IRQs to actions such as low-battery warning or poweroff.
- Dependencies/integration: parent CPCAP regmap/vendor detection, IIO channels (`battdetb`, `battp`, `chg_isense`, `batti`), a fixed-name nvmem device for battery ID, a power-supply named `usb` for charger interaction, and platform IRQ resources.
- Behavior: probe detects battery type, registers the battery supply, enables low-battery interrupts, calibrates the coulomb counter, and thereafter derives current/power/capacity from latest/previous CC samples while learning “full” and “empty” anchor points opportunistically at runtime.
- Risks/study notes: `cpcap_battery_detect_battery_type()` is called before `ddata->dev` is assigned, so warning/info paths can dereference a NULL device pointer; capacity and charge reporting return `-ENODATA` until full/empty anchors have been observed; battery ID matching depends on a hard-coded nvmem device name; `external_power_changed` is effectively a no-op.
