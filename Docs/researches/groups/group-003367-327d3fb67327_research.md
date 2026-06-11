## `sources/bpf-next/drivers/thermal/tegra/tegra-bpmp-thermal.c`
- Purpose: Tegra thermal sensor driver that proxies temperature and trip programming to BPMP firmware via `MRQ_THERMAL`, then exposes each discovered sensor as a Linux thermal zone.
- Important symbols: `tegra_bpmp_thermal_zone`, `tegra_bpmp_thermal`, `__tegra_bpmp_thermal_get_temp()`, `tegra_bpmp_thermal_set_trips()`, `bpmp_mrq_thermal()`, `tegra_bpmp_thermal_probe()`.
- Dependencies: Linux thermal core/workqueues/platform bus plus Tegra BPMP ABI types from `<soc/tegra/bpmp.h>` and `<soc/tegra/bpmp-abi.h>`. DT match is `"nvidia,tegra186-bpmp-thermal"`.
- Integration role: probe asks firmware whether `CMD_THERMAL_SET_TRIP` is supported, discovers max zones, registers only readable zones with `devm_thermal_of_zone_register()`, then installs an MRQ handler so BPMP “trip reached” notifications become `thermal_zone_device_update(..., THERMAL_TRIP_VIOLATED)`.
- Risks: firmware return codes are collapsed to generic `-EINVAL` except `-BPMP_EFAULT -> -EAGAIN`; unreadable zones are silently skipped; work items scheduled from BPMP notifications are not explicitly flushed on remove, relying on devm/lifetime ordering.
- Study notes: this file is the clearest example here of interruptless thermal integration where firmware owns the hardware and Linux mainly translates ABI messages into thermal core callbacks.

## `sources/bpf-next/drivers/thermal/tegra/tegra114-soctherm.c`
- Purpose: static SoC description for Tegra114 soctherm; no probe logic, only sensor/group/fuse constants exported as `tegra114_soctherm`.
- Important symbols/config: register bit masks for thermtrip and level0 thresholds, `tegra114_tsensor_config`, four `tegra_tsensor_group` descriptors, eight `tegra_tsensors[]`, `tegra114_soctherm_fuse`, `const struct tegra_soctherm_soc tegra114_soctherm`.
- Dependencies: `dt-bindings/thermal/tegra114-soctherm.h` for group IDs and local `"soctherm.h"` for structure layouts/register macros.
- Integration role: feeds a generic Tegra soctherm driver with sensor topology, calibration fuse layout, threshold grain (`1000` mC), and bits-per-threshold (`8`).
- Risks: all calibration coefficients and fuse offsets are hard-coded magic values; GPU and MEM share the same thermtrip threshold mask, so mistakes in shared register semantics would be hard to spot here.
- Study notes: compare with Tegra124/132/210 to see how only data tables change while the generic driver can stay stable.

## `sources/bpf-next/drivers/thermal/tegra/tegra124-soctherm.c`
- Purpose: Tegra124 flavor of the soctherm data tables.
- Important symbols/config: `tegra124_tsensor_config` differs from Tegra114 mainly in sampling values and `pdiv`; exported `tegra124_soctherm` sets `use_ccroc = false`, threshold grain `1000`, `bptt = 8`.
- Dependencies: `dt-bindings/thermal/tegra124-soctherm.h` and `"soctherm.h"`.
- Integration role: defines per-sensor base offsets, fuse calibration parameters, thermtrip masks, and fuse extraction rules (`FUSE_TSENSOR_COMMON`, `fuse_spare_realignment = 0x1fc`) for the shared Tegra soctherm implementation.
- Risks: comments say mask/shift bits are described elsewhere, so this file is only trustworthy when kept synchronized with the generic fuse-decoding code; all correctness hinges on static tables.
- Study notes: this is a good baseline table for later SoCs; Tegra132 reuses its dt-binding IDs, and Tegra210 keeps much of the same structure with wider thresholds.

## `sources/bpf-next/drivers/thermal/tegra/tegra132-soctherm.c`
- Purpose: Tegra132-specific soctherm tables, structurally very close to Tegra124.
- Important symbols/config: `tegra132_tsensor_config`, groups using `TEGRA124_SOCTHERM_SENSOR_*` IDs, mutable `static struct tegra_tsensor tegra132_tsensors[]`, `tegra132_soctherm_fuse`, exported `tegra132_soctherm` with `use_ccroc = true`.
- Dependencies: includes `tegra124-soctherm.h`, implying Tegra132 reuses Tegra124 sensor ID bindings.
- Integration role: provides calibration coefficients and fuse interpretation for the generic Tegra soctherm layer; `use_ccroc = true` is the notable behavioral knob vs 114/124.
- Risks: reuse of Tegra124 binding constants is efficient but easy to misread as a copy-paste artifact; most values differ only numerically, so regressions are likely table-entry mistakes rather than logic bugs.
- Study notes: the only obvious behavioral delta in the exported SoC descriptor is `use_ccroc`, so that flag is a key follow-up in the shared soctherm code.

## `sources/bpf-next/drivers/thermal/tegra/tegra210-soctherm.c`
- Purpose: Tegra210 soctherm data tables with 9-bit threshold fields and explicit thermtrip storage.
- Important symbols/config: wider thermtrip masks (`0x1ff` fields), `TEGRA210_THRESH_GRAIN = 500`, `TEGRA210_BPTT = 9`, `tegra210_soctherm_fuse`, `tegra210_tsensor_thermtrips[]`, exported `tegra210_soctherm`.
- Dependencies: local `"soctherm.h"`, Tegra fuse interface, and Tegra124 dt-binding IDs reused for sensor groups.
- Integration role: configures the shared Tegra soctherm driver for Tegra210’s wider threshold encoding, different fuse bit layout, and per-group thermtrip bookkeeping through `.thermtrips`.
- Risks: `tegra210_tsensor_thermtrips[]` is initialized only with sentinel `.id = TEGRA124_SOCTHERM_SENSOR_NUM`, so the generic driver must populate/interpret it correctly; threshold grain change from 1000 to 500 affects all conversions.
- Study notes: this file shows the main hardware-generation jump in the subset: wider thresholds plus explicit thermtrip state, not a new driver architecture.

## `sources/bpf-next/drivers/thermal/tegra/tegra30-tsensor.c`
- Purpose: full Tegra30 thermal sensor driver handling MMIO registers, fuse-based calibration, DT thermal-zone registration, interrupts, and suspend/resume.
- Important symbols: `tegra_tsensor`, `tegra_tsensor_channel`, `tegra_tsensor_hw_enable()/disable()`, `tegra_tsensor_get_temp()`, `tegra_tsensor_temp_to_counter()`, `tegra_tsensor_set_trips()`, ISR helpers, `tegra_tsensor_nvmem_setup()`, probe/PM ops.
- Dependencies: clocks, reset controller, Tegra fuse API, thermal core, hwmon bridge, IRQs, device tree. Hardware calibration uses fuse registers like `TEGRA30_FUSE_TSENSOR_CALIB` and spare bits.
- Integration role: registers up to two DT-backed thermal zones, translates between raw counters and milli-Celsius via calibrated quadratic formulas, programs HW thresholds for hot/critical handling, and emits `thermal_zone_device_update()` on interrupts.
- Risks: calibration path is brittle and fuse-version dependent; counter-to-temp math mixes integer rounding and a square root, so invalid or marginal calibration data can break both readings and trip programming; there is explicit race avoidance around `set_trips()` and IRQ enable, indicating sensitive register sharing.
- Study notes: this file is the richest example of a “native hardware” thermal driver in the subset, contrasting with BPMP/MMIO/IIO wrappers. The channel swap for older ATE versions is especially notable hardware bring-up knowledge encoded in software.

## `sources/bpf-next/drivers/thermal/testing/Makefile`
- Purpose: build glue for the thermal core testing facility.
- Important symbols/config: `obj-$(CONFIG_THERMAL_CORE_TESTING) += thermal-testing.o` and composite object list `thermal-testing-y := command.o zone.o`.
- Dependencies: Kconfig symbol `CONFIG_THERMAL_CORE_TESTING`.
- Integration role: packages the debugfs command parser and zone-template engine into one optional module/object.
- Risks: none in logic; behavior is entirely controlled by whether the config symbol is enabled.
- Study notes: useful entry point for locating the test facility’s implementation split.

## `sources/bpf-next/drivers/thermal/testing/command.c`
- Purpose: debugfs command frontend for the thermal testing facility.
- Important symbols: `enum tt_commands`, `tt_command_strings[]`, `tt_command_process()`, `tt_command_write()`, module init/exit creating `/sys/kernel/debug/thermal-testing/command`.
- Dependencies: debugfs and zone-management functions declared in `thermal_testing.h`.
- Integration role: parses small text commands like `addtz`, `deltz:<id>`, `tzaddtrip:<id>`, `tzreg:<id>`, `tzunreg:<id>` and dispatches to `zone.c`.
- Risks: fixed `TT_COMMAND_SIZE` of 16 limits command length; parser is simple `:` splitting with no whitespace/format robustness beyond `strim()`.
- Study notes: comments document the intended end-to-end test workflow better than the code itself; this file is the control plane, not the state machine.

## `sources/bpf-next/drivers/thermal/testing/thermal_testing.h`
- Purpose: tiny shared header for the testing facility.
- Important symbols: global debugfs root `d_testing` and lifecycle APIs `tt_add_tz()`, `tt_del_tz()`, `tt_zone_add_trip()`, `tt_zone_reg()`, `tt_zone_unreg()`, `tt_zone_cleanup()`.
- Dependencies: callers need debugfs types visible.
- Integration role: decouples command parsing (`command.c`) from template/zone implementation (`zone.c`).
- Risks: no internal structure declarations, so cross-file contracts are purely by function semantics.
- Study notes: minimal surface area suggests the testing subsystem is intentionally private to this directory.

## `sources/bpf-next/drivers/thermal/testing/zone.c`
- Purpose: implements thermal zone templates, trip templates, debugfs backing files, and dynamic registration of synthetic thermal zones for testing the thermal core.
- Important symbols: `tt_thermal_zone`, `tt_trip`, `tt_work`, `tt_add_tz()`, `tt_del_tz()`, `tt_zone_add_trip()`, `tt_zone_register_tz()`, `tt_zone_get_temp()`, `tt_zone_cleanup()`.
- Dependencies: debugfs, IDA, linked lists, workqueues, thermal core API `thermal_zone_device_register_with_trips()`.
- Integration role: creates a model where debugfs-backed template state can later be turned into a live `test_tz` thermal zone whose temperature is mutated through debugfs and pushed into the core via `thermal_zone_device_update(..., THERMAL_EVENT_TEMP_SAMPLE)`.
- Risks: debugfs mutations are intentionally deferred to workqueue context because direct debugfs manipulation from debugfs writes is considered synchronization-sensitive; manual `refcount` management plus async work means lifetime bugs are the main thing to audit.
- Study notes: good reference for in-kernel testing patterns around thermal trips, especially how writable `struct thermal_trip` data can be exercised through the sysfs paths created by the real thermal core.

## `sources/bpf-next/drivers/thermal/thermal-generic-adc.c`
- Purpose: generic thermal sensor driver that reads an IIO channel, optionally maps ADC values through a DT lookup table, and registers as a thermal zone plus an IIO temperature provider.
- Important symbols: `gadc_thermal_info`, `gadc_thermal_adc_to_temp()`, `gadc_thermal_get_temp()`, `gadc_iio_register()`, `gadc_thermal_read_linear_lookup_table()`, probe.
- Dependencies: IIO consumer/provider APIs, thermal core, DT property `temperature-lookup-table`, optional hwmon export.
- Integration role: bridges simple ADC-backed sensors into the thermal framework; if no lookup table exists and the channel type is `IIO_TEMP`, it assumes processed values are already milli-Celsius.
- Risks: lookup table interpolation assumes a particular ordering and pair layout with no explicit monotonicity validation; the log message says “DAC” where context is ADC/IIO temperature input.
- Study notes: dual registration is interesting here: one hardware reading service feeds both thermal and IIO user interfaces.

## `sources/bpf-next/drivers/thermal/thermal_core.c`
- Purpose: main thermal framework implementation covering governor lifecycle, zone/cooling-device registration, trip crossing logic, polling, PM handling, sysfs-class registration, and object binding.
- Important symbols: global lists/IDAs/workqueue, `thermal_register_governor()`, `thermal_set_governor()`, `__thermal_zone_device_update()`, `thermal_zone_handle_trips()`, `thermal_zone_device_register_with_trips()`, `__thermal_cooling_device_register()`, PM helpers `thermal_pm_prepare()/complete()`.
- Dependencies: `thermal_core.h`, hwmon bridge, netlink, thresholds, debugfs, kernel device model, workqueues, list/IDA infrastructure.
- Integration role: this is the hub all drivers above feed into. It owns thermal zone and cooling device objects, binds cooling devices to trips, drives governor callbacks, emits notifications/debug updates, and manages polling or recheck backoff around sensor failures.
- Risks: concurrency is intricate: multiple locks (`thermal_list_lock`, `thermal_governor_lock`, per-zone, per-cdev), delayed work reuse during resume, and state flags (`INIT`, `SUSPENDED`, `RESUMING`, `EXIT`) must stay coherent. Temperature read failures can eventually disable a zone after exponential backoff.
- Study notes: the trip-list partitioning (`trips_high`, `trips_reached`, `trips_invalid`) is the core algorithmic idea to understand; most higher-level behavior reduces to moving `thermal_trip_desc` nodes between those lists and then notifying governors/userspace.

## `sources/bpf-next/drivers/thermal/thermal_core.h`
- Purpose: private thermal-core header defining internal data structures, helper macros, guards, exported internal APIs, and default governor selection macros.
- Important symbols: `struct thermal_trip_desc`, `struct thermal_governor`, `struct thermal_zone_device`, `struct thermal_instance`, `for_each_trip_desc`, `trip_to_trip_desc`, `DEFINE_GUARD(thermal_zone, ...)`, `THERMAL_GOVERNOR_DECLARE`.
- Dependencies: public thermal API plus internal netlink/threshold/debugfs headers.
- Integration role: establishes the binary/layout contract among thermal core implementation files; especially important are flexible array `trips[]`, per-zone list heads, and function declarations shared across `thermal_core.c`, `thermal_sysfs.c`, `thermal_helpers.c`, and others.
- Risks: structure layout changes here ripple widely; `struct thermal_zone_device` embeds synchronization, work items, state flags, and debug/user-threshold lists, so misuse can create subtle cross-file bugs.
- Study notes: this file is the best map for understanding what pieces of per-zone state the rest of the subsystem manipulates.

## `sources/bpf-next/drivers/thermal/thermal_debugfs.c`
- Purpose: debugfs-based statistics and history for cooling devices and thermal zones.
- Important symbols: `struct thermal_debugfs`, `cdev_debugfs`, `tz_debugfs`, `thermal_debug_cdev_state_update()`, `thermal_debug_cdev_add/remove()`, `thermal_debug_tz_trip_up/down()`, `thermal_debug_update_trip_stats()`, `thermal_debug_tz_resume()`.
- Dependencies: debugfs, seq_file helpers, ktime, thermal core internals.
- Integration role: cooling devices get per-state residency and transition tables under `debugfs/thermal/cooling_devices/<id>/`; zones get mitigation episode histories under `debugfs/thermal/thermal_zones/<id>/mitigations`. Core calls into this file on trip crossings, cdev state changes, add/remove, and resume.
- Risks: stats are best-effort and lock-protected separately from thermal core locks, so readers should treat them as observational tooling, not authoritative control-plane state. Episodes assume trip IDs are manageable within current zone topology.
- Study notes: the mitigation episode model is sophisticated: one episode spans nested trip crossings, recording per-trip duration/min/avg plus episode max temperature.

## `sources/bpf-next/drivers/thermal/thermal_debugfs.h`
- Purpose: compile-time interface for thermal debugfs hooks.
- Important symbols: declarations for init/add/remove/update/resume hooks; no-op inline stubs when `CONFIG_THERMAL_DEBUGFS` is disabled.
- Dependencies: thermal zone/cooling device forward types and Kconfig.
- Integration role: lets the core call debug instrumentation unconditionally without `#ifdef` noise in call sites.
- Risks: stubbed-out behavior means any logic must not rely on side effects from these helpers.
- Study notes: this is a standard kernel pattern for optional instrumentation surfaces.

## `sources/bpf-next/drivers/thermal/thermal_helpers.c`
- Purpose: shared helper functions around zone temperature reads, cdev state updates, trend detection, and slope/offset accessors.
- Important symbols: `get_tz_trend()`, `thermal_trip_is_bound_to_cdev()`, `__thermal_zone_get_temp()`, `thermal_zone_get_temp()`, `__thermal_cdev_update()`, `thermal_cdev_update()`, `thermal_zone_get_slope()`, `thermal_zone_get_offset()`.
- Dependencies: thermal core internals, tracepoints, notification/debug helpers reached indirectly through cdev updates.
- Integration role: centralizes common behaviors used by the core and other files: emulated temperature override, “deepest target wins” cooling-device state resolution, and simple trend fallback when drivers do not implement `get_trend`.
- Risks: emulation is deliberately blocked above critical temperature; callers must respect locking contracts (`__thermal_zone_get_temp()` requires `tz->lock`, `__thermal_cdev_update()` expects cdev locking).
- Study notes: separating `__...` locked helpers from public wrappers is a recurring pattern in this subsystem.

## `sources/bpf-next/drivers/thermal/thermal_hwmon.c`
- Purpose: exposes thermal zones through hwmon sysfs, grouping zones with the same type into shared hwmon devices.
- Important symbols: `thermal_hwmon_device`, `thermal_hwmon_temp`, `thermal_add_hwmon_sysfs()`, `thermal_remove_hwmon_sysfs()`, `devm_thermal_add_hwmon_sysfs()`, `temp_input_show()`, `temp_crit_show()`.
- Dependencies: hwmon core, thermal core, per-zone `get_crit_temp` support, global `thermal_hwmon_list`.
- Integration role: creates `tempN_input` and optionally `tempN_crit` attributes for each thermal zone on a hwmon device named after the zone type with `-` replaced by `_`.
- Risks: grouping by normalized type means unrelated zones with identical type strings share one hwmon device; lookup/removal correctness depends on stable type strings and list integrity.
- Study notes: this is a compatibility/accessibility bridge, not a measurement backend; real values still come from `thermal_zone_get_temp()`.

## `sources/bpf-next/drivers/thermal/thermal_hwmon.h`
- Purpose: public thermal-hwmon bridge declarations plus no-op stubs when `CONFIG_THERMAL_HWMON` is off.
- Important symbols: `thermal_add_hwmon_sysfs()`, `devm_thermal_add_hwmon_sysfs()`, `thermal_remove_hwmon_sysfs()`.
- Dependencies: thermal types and Kconfig.
- Integration role: allows drivers and the core to opt into hwmon exposure without open-coding config checks.
- Risks: disabled builds silently skip hwmon creation, so functionality depending on hwmon userspace visibility must tolerate absence.
- Study notes: very small header; most behavior lives entirely in `thermal_hwmon.c`.

## `sources/bpf-next/drivers/thermal/thermal_mmio.c`
- Purpose: minimal thermal driver reading a temperature value directly from MMIO.
- Important symbols: `struct thermal_mmio`, `thermal_mmio_get_temperature()`, `thermal_mmio_probe()`, `al_thermal_init()`, OF match `"amazon,al-thermal"`.
- Dependencies: platform MMIO resource mapping, thermal OF zone registration, optional per-compatible init callback from `.data`.
- Integration role: generic wrapper for simple sensors where temperature is a masked MMIO register multiplied by a factor; currently only the Amazon AL implementation is wired in and uses `readb`, `mask=0xff`, `factor=1000`.
- Risks: no polling/trip programming logic beyond thermal core defaults; factor/mask correctness is entirely compatible-specific, and the driver logs the current temperature without validating whether the reading is sensible.
- Study notes: good example of the smallest possible thermal-zone provider.

## `sources/bpf-next/drivers/thermal/thermal_netlink.c`
- Purpose: generic-netlink control and notification plane for the thermal subsystem.
- Important symbols: `thermal_genl_family`, multicast groups, `thermal_genl_sampling_temp()`, event encoders like `thermal_notify_tz_*()` / `thermal_notify_cdev_*()`, command handlers for zone/cdev enumeration and user thresholds.
- Dependencies: generic netlink, public UAPI `<uapi/linux/thermal.h>`, thermal core iteration APIs, threshold helpers, capability checks for mutating commands.
- Integration role: emits sampling and event multicasts, exposes commands to query thermal zones/trips/temps/governors/cooling devices, and lets privileged users add/delete/flush per-zone user thresholds.
- Risks: event payload construction is repetitive and easy to desynchronize with UAPI attributes; some commands return `-EINVAL` for missing IDs/not found rather than more precise errors; threshold mutations are admin-only but otherwise directly affect runtime zone behavior.
- Study notes: this file makes the thermal core externally observable without sysfs polling; the split between sampling and event multicast groups is worth noting.

## `sources/bpf-next/drivers/thermal/thermal_netlink.h`
- Purpose: internal declarations for thermal netlink features and stubs when `CONFIG_THERMAL_NETLINK` is disabled.
- Important symbols: `struct thermal_genl_cpu_caps`, multicast-group enum, notifier event constants, notification/helper prototypes.
- Dependencies: notifier support and thermal forward declarations.
- Integration role: shared contract between the core and netlink implementation; lets the rest of the subsystem call notification hooks unconditionally.
- Risks: disabled builds drop all notifications silently via inline stubs.
- Study notes: together with the UAPI header, this defines the user-visible event/control surface.

## `sources/bpf-next/drivers/thermal/thermal_of.c`
- Purpose: device-tree parser and registrar for thermal zones described in `thermal-zones`.
- Important symbols: `thermal_of_get_trip_type()`, `thermal_of_populate_trip()`, `thermal_of_trips_init()`, `of_thermal_zone_find()`, `thermal_of_parameters_init()`, `thermal_of_should_bind()`, `thermal_of_zone_register()`, `devm_thermal_of_zone_register()`.
- Dependencies: OF APIs, thermal core, DT conventions such as `trips`, `thermal-sensors`, `cooling-maps`, `polling-delay`, `coefficients`, `critical-action`.
- Integration role: given a sensor node and sensor ID, it locates the owning thermal zone, parses trip points and zone parameters, installs OF-specific `should_bind` logic for cooling maps, registers the thermal zone, then enables it.
- Risks: correctness depends on DT schema discipline, but this file largely validates only presence/basic shape; parsed trip temperatures/hysteresis become live mutable thermal-trip objects. `critical-action` only affects zones whose ops did not already provide `.critical`.
- Study notes: this is the main bridge from firmware description into `thermal_zone_device_register_with_trips()`.

## `sources/bpf-next/drivers/thermal/thermal_sysfs.c`
- Purpose: sysfs interface implementation for thermal zones and cooling devices, including trip attributes and optional statistics.
- Important symbols: zone attrs `type/temp/mode/policy/...`, trip attr handlers `trip_point_*`, `thermal_zone_create_device_groups()`, cooling-device attrs `type/max_state/cur_state`, statistics helpers under `CONFIG_THERMAL_STATISTICS`.
- Dependencies: thermal core internals, kernel sysfs/device infrastructure, optional emulation/statistics configs.
- Integration role: materializes the user-space control surface for thermal objects. Trip temp/hysteresis writes update `struct thermal_trip`, notify userspace, and immediately rerun zone evaluation.
- Risks: writable sysfs attributes can change live trip topology and governor inputs; code carefully guards against invalid temperatures/hysteresis near `THERMAL_TEMP_INVALID`, but semantic mistakes from userspace are still easy. Cooling-device `cur_state_store()` bypasses governor logic and drives the device directly.
- Study notes: this file shows how the new trip-list model stays coherent when trip temperatures/hysteresis change at runtime.

## `sources/bpf-next/drivers/thermal/thermal_thresholds.c`
- Purpose: implementation of user-defined per-zone thresholds independent of firmware-defined trips.
- Important symbols: `struct user_threshold` list handling, `thermal_thresholds_init/exit()`, `thermal_thresholds_handle()`, `thermal_thresholds_add/delete/flush()`, `thermal_threshold_find_boundaries()`.
- Dependencies: thermal core locking and notification hooks, list sorting.
- Integration role: each zone holds a sorted `user_thresholds` list; on temperature updates the core asks this file both for boundary hints (`low/high`) and for notification generation when thresholds are crossed up or down.
- Risks: thresholds participate in trip programming decisions through `low/high`, so user actions can influence interrupt windows and polling behavior; duplicate-temperature handling merges directions onto one node, which is compact but easy to overlook.
- Study notes: unlike trips, thresholds are notification-oriented and do not directly invoke governors or critical actions.

## `sources/bpf-next/drivers/thermal/thermal_thresholds.h`
- Purpose: header for user-threshold support.
- Important symbols: `struct user_threshold` and all threshold lifecycle/query functions.
- Dependencies: list_head and thermal core consumers.
- Integration role: exposes the threshold subsystem to `thermal_core.c` and `thermal_netlink.c`.
- Risks: none beyond ordinary list/lifetime discipline; actual semantics live in the `.c`.
- Study notes: small but important because it defines the extra per-zone list that sits alongside real trips.

## `sources/bpf-next/drivers/thermal/thermal_trace.h`
- Purpose: tracepoint definitions for thermal-zone temperature samples, trip events, and cooling-device updates, plus optional CPU/devfreq thermal power traces.
- Important symbols: `TRACE_EVENT(thermal_temperature)`, `TRACE_EVENT(cdev_update)`, `TRACE_EVENT(thermal_zone_trip)`, and optional `thermal_power_*` events.
- Dependencies: tracepoint infrastructure, public thermal types, `thermal_core.h`, optional CPU thermal/devfreq configs.
- Integration role: included with `CREATE_TRACE_POINTS` from `thermal_core.c`, giving the subsystem standardized ftrace/perf hooks for runtime inspection.
- Risks: trace payload fields mirror internal state; if structures or semantics change without updating traces, observability becomes misleading even if code still builds.
- Study notes: useful companion to `thermal_debugfs.c`: tracepoints capture event streams, while debugfs records accumulated histories.
