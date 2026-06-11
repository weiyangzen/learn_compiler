## `sources/bpf-next/drivers/power/sequencing/pwrseq-thead-gpu.c`
- Purpose: auxiliary `pwrseq` provider for the TH1520 GPU power-up/down sequence, coordinating a parent-owned `gpu-clkgen` reset with consumer-owned GPU clocks and GPU reset.
- Important symbols: `struct pwrseq_thead_gpu_ctx` caches provider state plus matched consumer resources; `pwrseq_thead_gpu_enable()` orders `clk_bulk_prepare_enable()` -> deassert clkgen reset -> `udelay(1)` -> deassert GPU reset; `pwrseq_thead_gpu_disable()` reverses this; `pwrseq_thead_gpu_match()` binds only `thead,th1520-gpu` consumers whose `power-domains` entry points at the parent AON node with `TH1520_GPU_PD`.
- Dependencies/configuration: Linux auxiliary bus, clock/reset frameworks, OF graph parsing, `linux/pwrseq/provider.h`, and DT binding constants from `thead,th1520-power.h`.
- Integration role: registered as auxiliary device `th1520_pm_domains.pwrseq-gpu`; exposes one target, `"gpu-power"`, backed by unit `"gpu-power-sequence"`, so a GPU driver can request the sequence by target name.
- Risks: consumer resources are manually allocated and cached for one consumer only; the code assumes pwrseq core serializes matching/use. `enable()`/`disable()` hard-fail with `-ENODEV` until a match succeeds. Timing guarantee is encoded as a fixed `udelay(1)`, so correctness depends on the documented worst-case clock assumption remaining true.
- Study notes: the key detail is split resource ownership across two DT nodes; `match()` is the bridge that converts a generic power-sequence request into concrete GPU clocks/reset handles.

## `sources/bpf-next/drivers/power/supply/88pm860x_battery.c`
- Purpose: Marvell 88PM860x battery monitor/fuel-gauge style driver exposing battery presence, capacity, voltage, current, and temperature through the power-supply class.
- Important symbols: `struct pm860x_battery_info` stores PMIC handles, IRQs, calibration data, and cached SOC state; `measure_*()` helpers decode PMIC registers; `calc_ocv()`, `calc_soc()`, `calc_capacity()` combine OCV and coulomb-counter accounting; `pm860x_init_battery()` programs PMIC measurement paths and restores SOC from RTC-backed registers.
- Dependencies/configuration: depends on `linux/mfd/88pm860x.h`, platform IRQs, power-supply core, and `BATTERY_88PM860X` Kconfig. Charger coupling is explicit through `POWER_SUPPLY_PROP_CHARGE_FULL` and `external_power_changed`.
- Integration role: registers PSU `"battery-monitor"`; the charger driver looks it up by name and uses its properties for FSM decisions, full-charge notification, and temperature gating.
- Risks: `measure_vbatt()` sleep-mode path computes `ret = ...` but then uses `*data` in the conversion, which looks like a real bug/uninitialized-value path. `calc_ccnt()` reads `CCNT_SNEG` but never stores it in `ccnt->sneg`. `pm860x_init_battery()` runs before probe fills default `max_capacity`/`resistor`, so startup SOC/OCV compensation initially uses zeroed defaults. `set_charger_current()` does not validate `pm860x_reg_read()` failure before deriving `*old`.
- Study notes: this is an old-style mixed estimation driver: OCV lookup from `array_soc`, RTC-persisted SOC, and cumulative coulomb counting are all blended, with extra heuristics near low voltage and during discharge.

## `sources/bpf-next/drivers/power/supply/88pm860x_charger.c`
- Purpose: charger-side driver for 88PM860x, implementing a small charging FSM around PM8607/PM8606 registers and exporting a USB power-supply device.
- Important symbols: `struct pm860x_charger_info` tracks online/present/allowed state and seven IRQ lines; `set_charging_fsm()` switches among `FSM_INIT`, `FSM_DISCHARGE`, `FSM_PRECHARGE`, `FSM_FASTCHARGE`; `start_precharge()`, `start_fastcharge()`, `stop_charge()` perform concrete register programming.
- Dependencies/configuration: depends on `CHARGER_88PM860X`, which itself depends on `BATTERY_88PM860X`; uses the battery PSU named `"battery-monitor"` via `power_supply_get_by_name()`, plus dual I2C clients for PM8607 and companion PM8606.
- Integration role: registers PSU `"usb"` and reacts to PMIC IRQs for charger detect, temperature, voltage thresholds, charge done, and faults. It notifies the battery driver on full charge by setting `POWER_SUPPLY_PROP_CHARGE_FULL`.
- Risks: IRQ collection and registration are fragile: probe compacts valid IRQs into `info->irq[]`, but later requests all `ARRAY_SIZE(info->irq)` entries instead of `info->irq_nums`, so missing IRQs can turn into requests for zero/uninitialized slots and descriptor ordering can drift from actual resources. Control flow also relies on global PSU name lookup rather than direct linkage.
- Study notes: the FSM is voltage-threshold based, not a generic charge framework. `allowed` is the central gate bit, driven by USB presence, battery temperature, and exception/vchg handlers.

## `sources/bpf-next/drivers/power/supply/Kconfig`
- Purpose: Kconfig menu for the power-supply subsystem and individual battery/charger drivers.
- Important symbols/configuration: `POWER_SUPPLY` enables the subsystem; `POWER_SUPPLY_DEBUG` drives `-DDEBUG`; `POWER_SUPPLY_HWMON` enables hwmon export; the relevant local options are `BATTERY_88PM860X`, `CHARGER_88PM860X`, `AB8500_BM`, plus many other driver toggles.
- Dependencies: entries encode subsystem requirements such as `MFD_88PM860X`, `MFD_AB8500`-style support, I2C, IIO, OF, regulators, and extcon.
- Integration role: this file is the build-time entry point that determines whether the 88PM860x and AB8500 objects in the companion `Makefile` are compiled and linked.
- Risks: `CHARGER_88PM860X` explicitly depends on `BATTERY_88PM860X`, so the charger cannot be built without the battery monitor. `AB8500_BM` is `bool`, not `tristate`, so its multi-object stack is either built-in or absent.
- Study notes: for this subset, the fastest trace is `Kconfig symbol -> Makefile object -> driver file`.

## `sources/bpf-next/drivers/power/supply/Makefile`
- Purpose: maps `CONFIG_*` symbols to the power-supply core objects and individual driver objects/modules.
- Important symbols/configuration: `subdir-ccflags-$(CONFIG_POWER_SUPPLY_DEBUG) := -DDEBUG`; `obj-$(CONFIG_BATTERY_88PM860X) += 88pm860x_battery.o`; `obj-$(CONFIG_CHARGER_88PM860X) += 88pm860x_charger.o`; `obj-$(CONFIG_AB8500_BM) += ab8500_bmdata.o ab8500_charger.o ab8500_fg.o ab8500_btemp.o ab8500_chargalg.o`.
- Dependencies/integration: mirrors the Kconfig selections and shows the AB8500 stack is a multi-object built-in/module bundle, whereas the 88PM860x battery and charger are separate objects.
- Risks: build composition matters for symbol visibility: AB8500 headers export globals/prototypes used across those objects, so partial selection is impossible by design. `-DDEBUG` changes logging behavior across the whole subdir, not per-driver.
- Study notes: useful for module naming and linkage expectations; the file also shows that the TH1520 pwrseq driver is outside this `drivers/power/supply` build unit.

## `sources/bpf-next/drivers/power/supply/ab8500-bm.h`
- Purpose: shared register definitions, constants, data structures, and cross-file prototypes for the AB8500 battery-management stack.
- Important symbols: large register/bitfield namespace for charger, gas gauge, RTC, and BATCTRL; `struct ab8500_fg_parameters`, `ab8500_maxim_parameters`, `ab8500_bm_capacity_levels`, `ab8500_bm_charger_parameters`, and `ab8500_bm_data`; exported APIs such as `ab8500_fg_get()` and `ab8500_bm_of_probe()`.
- Dependencies/configuration: includes `linux/kernel.h` and relies on power-supply battery-info types through embedded pointers in `ab8500_bm_data`.
- Integration role: this is the ABI-like contract between `ab8500_bmdata.c`, `ab8500_btemp.c`, `ab8500_chargalg.c`, and the unseen FG/charger pieces; the global `ab8500_bm_data` is the shared configuration object.
- Risks: many chip-cut-specific constants are encoded directly in the header, so misuse across AB8500 variants would be easy. Shared global configuration is mutable and process-wide, not per-device.
- Study notes: treat this as the semantic map for the AB8500 stack: register offsets plus policy/config structs live together here.

## `sources/bpf-next/drivers/power/supply/ab8500-chargalg.h`
- Purpose: lightweight interface between the AB8500 charging algorithm and underlying charger implementations.
- Important symbols: `struct ux500_charger_ops` with `enable`, `check_enable`, `kick_wd`, and `update_curr`; `struct ux500_charger` bundling a power-supply handle, capability limits, watchdog refresh, and enabled state; `psy_to_ux500_charger()` helper reads `drv_data`.
- Dependencies/configuration: built on top of the power-supply core; valid only for PSUs of type `POWER_SUPPLY_TYPE_MAINS` or `POWER_SUPPLY_TYPE_USB` whose `drv_data` is a `struct ux500_charger`.
- Integration role: `ab8500_chargalg.c` discovers AC/USB charger backends through the PSU graph and then drives them through this ops table instead of hard-coding register access.
- Risks: the contract is implicit and type-based; if a PSU advertises the right type but different `drv_data`, the cast helper becomes unsafe.
- Study notes: this header defines the abstraction boundary that lets the charging FSM stay backend-agnostic.

## `sources/bpf-next/drivers/power/supply/ab8500_bmdata.c`
- Purpose: default policy/configuration source for AB8500 battery management plus DT battery-info normalization.
- Important symbols: default OCV table `ocv_cap_tbl`, temperature-to-resistance table `temp_to_batres_tbl_thermistor`, maintenance table `ab8500_maint_charg_table`, static defaults for capacity/FG/maximization/charger parameters, global `ab8500_bm_data`, and `ab8500_bm_of_probe()/remove()`.
- Dependencies/configuration: depends on `power_supply_get_battery_info()` data from firmware/DT and fills in missing fields with safe defaults.
- Integration role: shared initialization layer consumed by the rest of the AB8500 stack; `ab8500_bm_data` is referenced directly by charger/temperature/algorithm code.
- Risks: `if (bi->charge_term_current_ua)` unconditionally overwrites any nonzero termination current with `200000`, which looks like a logic bug and likely should have been a missing-value check. Defaults are global rather than per-instance, so multiple devices would share mutated state.
- Study notes: this file is policy-heavy rather than hardware-heavy. It is the place to audit default charge limits, maintenance behavior, and OCV calibration assumptions.

## `sources/bpf-next/drivers/power/supply/ab8500_btemp.c`
- Purpose: AB8500 battery temperature and battery-ID driver combining thermal-zone readings, BATCTRL resistance measurement, IRQ-derived thermal events, and a power-supply interface.
- Important symbols: `struct ab8500_btemp`, event/range structs, periodic worker `ab8500_btemp_periodic_work()`, BATCTRL resistance helpers, IRQ handlers for battery removal and thermal thresholds, and PSU `"ab8500_btemp"`.
- Dependencies/configuration: requires thermal zone `"battery-thermal"`, IIO channel `"bat_ctrl"`, ABX500 register access, and an FG provider reachable through `ab8500_fg_get()`. Uses the component framework to defer workqueue startup until binding.
- Integration role: exports battery-present/temp signals and tracks AC/USB external power changes to alter periodic measurement cadence; it also validates the battery pack via the BATCTRL identification resistor.
- Risks: `ab8500_btemp_get_temp()` initializes `temp = 0` and then compares that zero against threshold limits before possibly returning `di->bat_temp`, so the event-based clamping logic looks wrong. Probe adds the device to `ab8500_btemp_list`, but visible remove path does not `list_del()`. Battery-ID failure is only logged, so the driver may continue with an unknown pack.
- Study notes: this driver mixes two temperature paths: continuous thermal-zone polling for actual temperature and PMIC IRQ thresholds for coarse event classification/hysteresis.

## `sources/bpf-next/drivers/power/supply/ab8500_chargalg.c`
- Purpose: central AB8500 charging state machine coordinating battery telemetry, charger health, temperature policy, safety timers, maintenance charging, and charger backend ops.
- Important symbols: `enum ab8500_chargalg_states` plus `states[]` names; `struct ab8500_chargalg` with charger/battery/event state, timers, and workqueues; `ab8500_chargalg_algorithm()`; backend control helpers `ab8500_chargalg_ac_en()`, `usb_en()`, `update_chg_curr()`, `stop_charging()`, `start_charging()`.
- Dependencies/configuration: depends on the power-supply graph, `ab8500-bm.h` defaults, `ab8500-chargalg.h` charger ops, hrtimers, workqueues, and component binding. It consumes properties from battery, AC, USB, and temperature-related PSUs by iterating all PSUs that list `"ab8500_chargalg"` in `supplied_to`.
- Integration role: this is the policy/orchestration layer for the AB8500 stack. It does not touch charger registers directly; instead it translates aggregated PSU state into charger ops and exported `STATUS/HEALTH`.
- Risks: the “charger current maximization” code in the visible file only reacts to bad conditions and resets current, but no visible path actually increases current above the original setpoint, so the maximization feature appears incomplete here. Behavior also depends heavily on PSU naming/type contracts and external `supplied_to` wiring.
- Study notes: the state machine order matters: charger presence and fatal conditions are checked before steady-state charging paths, then maintenance charging and restart logic sit on top of normal CC/CV charging.
