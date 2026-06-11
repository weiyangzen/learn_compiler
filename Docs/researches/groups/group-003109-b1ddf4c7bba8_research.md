## `sources/bpf-next/drivers/power/supply/qcom_smbb.c`
- Purpose: Qualcomm PM8226/PM8941 SMBB charger driver exposing three `power_supply` devices (`smbb-bif`, `smbb-usbin`, `smbb-dcin`), one USB `extcon`, and an OTG `regulator`.
- Important symbols/config: `struct smbb_charger` is the central state holder; `smbb_charger_attrs[]` maps DT properties and hardware encodings for charge voltage/current limits; `smbb_charger_setup[]` is the post-probe register-init script; status is tracked in a software bitfield (`STATUS_*`) updated from named IRQs.
- Dependencies/integration: uses parent PMIC `regmap`, DT properties such as `reg`, `qcom,disable-dc`, `qcom,jeita-extended-temp-range`, and charger tuning properties; integrates with `power_supply`, `extcon`, and `regulator` subsystems.
- Risks: many charger decisions depend on cached IRQ-derived status rather than fresh register reads; `smbb_bat_temp_handler()` sets `STATUS_BAT_HOT` when hot but does not explicitly clear it when temperature returns OK, so the hot bit can persist until another path overwrites state; register init is revision-filtered by `rev_mask`, so studying the revision encoding is important.
- Study notes: trace probe order carefully: read revision, parse/write attributes, register PSYs/extcon/regulator, prime IRQ state by directly calling handlers, then apply JEITA and init table. The attribute conversion helpers (`*_fn`, `smbb_hw_lookup`) are the key to understanding all DT-to-register translation.

## `sources/bpf-next/drivers/power/supply/qcom_smbx.c`
- Purpose: Qualcomm SMB2-family charger driver for PMI8998/PM660-class PMICs, exposing one USB `power_supply` with charger type detection, live USB voltage/current reads through IIO, and watchdog/plug IRQ handling.
- Important symbols/config: `struct smb_chip`; `smb_init_seq[]` is the downstream-derived register script; APSD logic is in `smb_apsd_get_charger_type()` and `smb_status_change_work()`; current encoding uses `CURRENT_SCALE_FACTOR` (25 mA/step).
- Dependencies/integration: parent `regmap`, DT `reg`, IIO channels `usbin_v`/`usbin_i`, battery info from `power_supply_get_battery_info()`, named platform IRQs (`bat-ov`, `usb-plugin`, `usbin-icl-change`, `wdog-bark`), and wake IRQ support.
- Risks: `smb_get_prop_health()` switches on the full `BATTERY_CHARGER_STATUS_2` register value instead of masking, so combined status bits can be misreported as `POWER_SUPPLY_HEALTH_GOOD`; `smb_handle_wdog_bark()` writes `BARK_BITE_WDOG_PET` without adding `chip->base`, unlike most other register accesses, which looks like a real base-offset bug; charger type settling depends on delayed APSD retries and reruns.
- Study notes: the user-visible current limit comes from runtime `ICL_STATUS`, not just the programmed target. Probe also rewrites float voltage from battery info, so DT battery tables materially affect hardware state.

## `sources/bpf-next/drivers/power/supply/rk817_charger.c`
- Purpose: Rockchip RK817 battery/charger driver combining charger control, fuel-gauge style state-of-charge tracking, ADC calibration, and BSP-compatible NVRAM persistence.
- Important symbols/config: `struct rk817_charger`; ADC/charge conversion macros (`ADC_TO_CURRENT`, `CHARGE_TO_ADC`, `ADC_TO_CHARGE_UAH`); `rk817_battery_init()` programs charger thresholds and current/voltage limits from battery info; `rk817_read_props()` refreshes all live battery/charger fields; delayed work polls every 8 seconds.
- Dependencies/integration: depends on `struct rk808`/`regmap` from MFD, a `charger` child DT node, battery info properties, platform IRQs for plug-in/plug-out, and PM suspend/resume hooks.
- Risks: this driver mirrors vendor behavior heavily and ignores many `regmap_*` return values during normal refresh/calibration, so transient bus failures can silently skew cached state; the SOC comments/use are thousandths of a percent, but `rk817_read_battery_nvram_values()` clamps `soc` to `10000`, which is inconsistent with the rest of the file where full is `100000`; unplug IRQ handler rewrites input-limit registers because hardware apparently resets them, so missed IRQs could leave limits wrong.
- Study notes: the most important logic is boot-time reconstruction of SOC/full-charge capacity in `rk817_read_or_set_full_charge_on_boot()` and full-charge recalibration in `rk817_bat_calib_cap()`. The code is as much persistence/recovery logic as charger control.

## `sources/bpf-next/drivers/power/supply/rn5t618_power.c`
- Purpose: RICOH RN5T618/RC5T619 power driver exposing separate battery, USB, and adapter `power_supply` devices with current-limit control and fuel-gauge reads.
- Important symbols/config: `struct rn5t618_power_info`; charger-state constants (`CHG_STATE_*`); current conversion macros `TO_CUR_REG`/`FROM_CUR_REG`; `rn5t618_battery_read_doublereg()` retries 16-bit reads to avoid races while registers are updating.
- Dependencies/integration: uses the RN5T618 MFD `regmap`, optional IIO channels `vusb` and `vadp`, and regmap IRQ translation (`RN5T618_IRQ_CHG`) for change notification.
- Risks: helpers for battery voltage/current/temp/time rely on raw register formulas with little validation beyond sentinel `65535` for TTE/TTF; battery charge-current setter rejects `>= CHG_MAX_CUR`, so the nominal maximum cannot be programmed exactly; USB type reporting is only available for `RC5T619`.
- Study notes: the three PSYs are mostly thin views over shared hardware state. Battery status interpretation is centralized in `rn5t618_decode_status()`, while USB/ADP online status comes from the high bits of `RN5T618_CHGSTATE`.

## `sources/bpf-next/drivers/power/supply/rt5033_battery.c`
- Purpose: very small RT5033 fuel-gauge driver exposing voltage, OCV, presence, capacity, and status as a battery `power_supply`.
- Important symbols/config: `struct rt5033_battery`; `rt5033_battery_get_watt_prop()` decodes 12-bit voltage-style readings from paired high/low registers; status is proxied from a supplier via `power_supply_get_property_from_supplier()`.
- Dependencies/integration: standalone I2C client with its own regmap, plus a supplier relationship to another power-supply device for charge status.
- Risks: most `regmap_read()` calls ignore return codes, so read failures can silently produce stale/zero values; capacity reads only `RT5033_FUEL_REG_SOC_H`, so the exported capacity resolution is whatever the high byte alone represents.
- Study notes: there is no interrupt handling, caching, or policy logic here. This file is primarily register decoding glue around the RT5033 fuel-gauge block.

## `sources/bpf-next/drivers/power/supply/rt5033_charger.c`
- Purpose: RT5033 charger driver that programs pre/fast/constant-charge parameters from battery info and switches among charging, USB-limited charging, OTG boost, and disconnect states based on extcon notifications.
- Important symbols/config: `struct rt5033_charger`; `rt5033_charger_data` carries battery-info-derived limits; `rt5033_charger_reg_init()` performs core charger setup; extcon state changes are funneled through `rt5033_charger_extcon_work()`.
- Dependencies/integration: parent MFD `regmap`, `power_supply_get_battery_info()`, `extcon` connector discovery via `richtek,usb-connector`, and workqueue-based deferred mode switching.
- Risks: charger `online`, `otg`, and `mivr_enabled` are software-tracked flags, so extcon correctness is central; if no extcon is found, the driver keeps the programmed charger setup but loses automatic source/OTG state transitions; the extcon worker assumes a scan from `EXTCON_USB_HOST` through `EXTCON_CHG_USB_PD` is meaningful for finding the active connector.
- Study notes: the file separates register programming from policy. The interesting part is not property handling but how SDP enables MIVR, host mode enables OTG, and all other charger-like connectors use normal charging.

## `sources/bpf-next/drivers/power/supply/rt9455_charger.c`
- Purpose: full RT9455 charger driver with register-field abstraction, `power_supply` export, USB-phy-driven charge/boost mode transitions, IRQ fault handling, and software-enforced charging timeout.
- Important symbols/config: `enum rt9455_fields` plus `rt9455_reg_fields[]` define the whole register ABI; lookup tables (`rt9455_ichrg_values`, `rt9455_voreg_values`, `rt9455_mivr_values`, etc.) convert register selectors to physical units; `rt9455_hw_init()` applies device-specific policy from firmware properties.
- Dependencies/integration: I2C/regmap/regmap-field stack, optional USB PHY notifier, DT or ACPI properties (`richtek,*`), threaded IRQ handling, and several deferrable delayed works (`pwr_rdy_work`, `max_charging_time_work`, `batt_presence_work`).
- Risks: hardware safety timer is explicitly disabled and replaced with `max_charging_time_work`, so timeout protection depends on the driver/workqueue running; health reporting inspects IRQ/status registers rather than a separate latched fault model, so understanding clear-on-read/latch semantics in the chip matters; battery-absence handling dynamically masks/unmasks interrupts and reschedules polling work, which is easy to regress.
- Study notes: read probe in three layers: property discovery, optional USB PHY hookup, then `rt9455_hw_init()`. The IRQ path is the core behavioral logic, especially the way CHRVPI is deferred into `pwr_rdy_work` to distinguish plug/unplug after status settles.

## `sources/bpf-next/drivers/power/supply/rt9467-charger.c`
- Purpose: Richtek RT9466/RT9467 charger driver exposing a USB `power_supply`, OTG regulator, ADC-backed telemetry, BC1.2 USB type reporting, AICL support, and regmap-IRQ-driven event handling.
- Important symbols/config: `struct rt9467_chg_data`; `rt9467_ranges[]` drives most selector/value conversions; `rt9467_chg_fields[]` defines the register-field ABI; `rt9467_do_charger_init()` performs initial policy setup; `rt9467_run_aicl()` triggers hardware AICL and waits for completion.
- Dependencies/integration: I2C regmap, regmap-field bulk alloc, regmap IRQ chip, regulator framework for OTG, power-supply sysfs attributes (`sysoff_enable`), and GPIOs for charge-enable / optional OTG enable parsing.
- Risks: ADC scaling is nontrivial and partly dynamic; the `RT9467_ADC_IBAT` conversion has a visible scale jump to `500000` in the high-current case, which looks suspicious next to the surrounding `28500/31500` factors and deserves source/datasheet verification; AICL depends on a completion signaled from IRQ `RT9467_IRQ_CHG_AICLM`, so IRQ wiring failures become user-visible timeouts.
- Study notes: separate “register field/range” plumbing from policy. The driver’s public API mostly maps to range helpers, while the more device-specific behavior lives in IRQ handlers (`statc`, `usb_state`, `wdt`, `aiclmeas`) and the ADC path.

## `sources/bpf-next/drivers/power/supply/rt9471.c`
- Purpose: Richtek RT9470/RT9471-family charger driver providing charger controls, BC1.2 charger-type/current classification, OTG regulator support, sysfs toggles, and IRQ-driven power-supply updates.
- Important symbols/config: `struct rt9471_chip`; `rt9471_reg_fields[]` and `rt9471_chg_ranges[]` define the register/value ABI; `rt9471_init_regs[]` is the startup patch; cached attach results live in `psy_usb_type`/`psy_usb_curr` under `var_lock`.
- Dependencies/integration: I2C regmap + regmap IRQ chip, optional charge-enable GPIO, `power_supply`, regulator framework, and sysfs attributes `sysoff_enable` and `port_detect_enable`.
- Risks: USB type/current are software-cached from BC1.2 done and detach IRQs rather than recomputed on each get, so missed IRQs would leave stale classification; no explicit health property is exported even though the chip has many fault IRQs; initialization disables BC1.2 in the register patch and only enables it after IRQ setup, so early attach behavior depends on probe completing.
- Study notes: this file is structurally similar to `rt9467-charger.c` but simpler. The main things to trace are the BC1.2 result mapping in `rt9471_bc12_done_handler()` and the register-field/range helpers used by all set/get property paths.
