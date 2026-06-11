## `sources/bpf-next/drivers/thermal/thermal_trace_ipa.h`
- Purpose: defines three ftrace tracepoints for the thermal power allocator path: `thermal_power_allocator`, per-actor `thermal_power_actor`, and PID-term reporting `thermal_power_allocator_pid`.
- Important symbols: `TRACE_SYSTEM thermal_power_allocator`; each `TRACE_EVENT` captures a `thermal_zone_device *tz` plus allocator state such as requested/granted power, temperature deltas, and PID components.
- Dependencies: `<linux/tracepoint.h>`, local `thermal_core.h`, and `define_trace.h`; relies on `tz->id` and kernel tracepoint infrastructure.
- Integration role: instrumentation-only header included by the thermal IPA implementation so runtime allocator behavior can be observed without affecting control logic.
- Risks: `num_actors` is declared as `int` in `TP_PROTO` but stored as `size_t` in the trace entry; `TP_printk()` for `thermal_power_allocator` omits `num_actors`, so one captured field is not emitted in text output.
- Study notes: this is trace ABI surface for tooling/scripts; `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE thermal_trace_ipa` are required for generated trace code.

## `sources/bpf-next/drivers/thermal/thermal_trip.c`
- Purpose: small helper unit around thermal trip iteration, naming, locking, and trip-window programming.
- Important symbols: `trip_type_names[]`, `thermal_trip_type_name()`, `for_each_thermal_trip()`, locked wrapper `thermal_zone_for_each_trip()`, `thermal_zone_set_trips()`, and `thermal_zone_trip_id()`.
- Dependencies: local `thermal_core.h`; uses `for_each_trip_desc`, `trip_to_trip_desc`, `guard(thermal_zone)`, `tz->ops.set_trips`, `lockdep_assert_held`, and device logging.
- Integration role: shared utility layer for thermal zone drivers and core code to enumerate trips and update hardware low/high windows consistently.
- Risks: `thermal_zone_trip_id()` assumes the passed `trip` belongs to `tz->trips`; misuse would yield invalid pointer arithmetic. `thermal_zone_set_trips()` caches previous bounds, so stale `prev_low_trip`/`prev_high_trip` state would suppress hardware updates.
- Study notes: exported GPL symbols are `for_each_thermal_trip()` and `thermal_zone_for_each_trip()`, indicating intended cross-driver reuse.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/Kconfig`
- Purpose: Kconfig surface for TI SoC thermal support, splitting generic bandgap support from SoC-family-specific enable flags.
- Important configuration: `TI_SOC_THERMAL` is the top-level tristate; `TI_THERMAL` enables generic thermal-framework bindings; per-SoC bools are `OMAP3_THERMAL`, `OMAP4_THERMAL`, `OMAP5_THERMAL`, `DRA752_THERMAL`.
- Dependencies: all family options depend on `TI_SOC_THERMAL`; architecture gating is explicit (`ARCH_OMAP3`, `ARCH_OMAP4`, `SOC_OMAP5`, `SOC_DRA7XX`) with `COMPILE_TEST` escape hatches.
- Integration role: controls which data tables and driver code are compiled and which OF matches become meaningful.
- Risks: `OMAP3_THERMAL` help explicitly says “Say 'N' here” because hardware is inaccurate; enabling it anyway is supported but discouraged.
- Study notes: `TI_THERMAL` is separate from `TI_SOC_THERMAL`, so the low-level bandgap driver can build without the generic thermal framework glue.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/Makefile`
- Purpose: build composition for the TI thermal driver family.
- Important configuration: always builds `ti-bandgap.o` into `ti-soc-thermal.o` when `CONFIG_TI_SOC_THERMAL=y/m`; conditionally adds `ti-thermal-common.o` and SoC-specific data objects.
- Dependencies: maps directly to Kconfig options such as `CONFIG_TI_THERMAL`, `CONFIG_DRA752_THERMAL`, `CONFIG_OMAP*_THERMAL`.
- Integration role: assembles a single platform driver plus the selected SoC description tables.
- Risks: no compile-time guard here prevents inconsistent Kconfig combinations; correctness depends on Kconfig dependency graph.
- Study notes: all SoC variation is data-driven via extra `*-thermal-data.o` objects, not separate driver implementations.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/dra752-bandgap.h`
- Purpose: register map, bit definitions, ADC-table bounds, frequency limits, and threshold constants for DRA752 bandgap sensors.
- Important symbols: per-domain register offsets for `CORE`, `IVA`, `MPU`, `DSPEVE`, `GPU`; common control/status offsets; masks like `DRA752_BANDGAP_CTRL_1_FREEZE_*`; ADC bounds `540..945`; hot/cold thresholds mostly `800/795`.
- Dependencies: relies on standard kernel bit macros (`BIT`) and is consumed by DRA752 data tables.
- Integration role: hardware description layer used by `dra752-thermal-data.c` and ultimately by the generic `ti-bandgap` accessors.
- Risks: comments state it is auto-generated; any mismatch with silicon/TRM propagates into all sensor programming. Threshold and frequency constants are duplicated per domain, increasing maintenance surface.
- Study notes: base offsets are relative to `FUSE_OPP_BGAP_GPU`, so data code must use the correct base resource mapping.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/dra752-thermal-data.c`
- Purpose: instantiates DRA752 sensor register descriptors, threshold/frequency descriptors, ADC-to-temperature conversion table, and final `ti_bandgap_data`.
- Important symbols: five `temp_sensor_registers` instances, five `temp_sensor_data` instances, `dra752_adc_to_temp[]`, and exported config object `dra752_data`.
- Dependencies: `ti-thermal.h`, `ti-bandgap.h`, `dra752-bandgap.h`; callbacks include `ti_thermal_expose_sensor`, `ti_thermal_remove_sensor`, and CPU cooling registration for the `cpu` domain.
- Integration role: pure data backend for the generic TI bandgap driver; selects features such as `FREEZE_BIT`, `TALERT`, `COUNTER_DELAY`, `HISTORY_BUFFER`, and `ERRATA_814`.
- Risks: large hand-maintained conversion table is correctness-critical; any offset/mask mismatch breaks temperature reads or interrupts for one domain. Only MPU registers cooling, so other domains expose temperature but no cooling hook here.
- Study notes: `sensor_count = 5`; all domains share the same PCB gradient constants from `ti-thermal.h`.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/omap3-thermal-data.c`
- Purpose: describes OMAP34xx and OMAP36xx thermal sensor register layouts and ADC lookup tables.
- Important symbols: `omap34xx_mpu_temp_sensor_registers`, `omap36xx_mpu_temp_sensor_registers`, corresponding `temp_sensor_data`, two 128-entry `adc_to_temp` tables, and exported `omap34xx_data` / `omap36xx_data`.
- Dependencies: `ti-thermal.h` and `ti-bandgap.h`; uses only one sensor per SoC, domain `"cpu"`, with no cooling registration callbacks.
- Integration role: enables generic `ti-bandgap.c` to support older OMAP3 variants using data-only differences.
- Risks: both configs set `TI_BANDGAP_FEATURE_UNRELIABLE`; comments warn about sensor placement/accuracy. Tables saturate at `125000`, so out-of-range readings above the calibrated top collapse.
- Study notes: fixed `min_freq=max_freq=32768` shows no meaningful programmable bandgap clock scaling for these parts.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/omap4-thermal-data.c`
- Purpose: data definitions for OMAP4430, OMAP4460, and OMAP4470.
- Important symbols: one `temp_sensor_registers` for OMAP4430, one richer register set for OMAP4460 reused by OMAP4470, separate threshold structures, `omap4430_adc_to_temp[]`, `omap4460_adc_to_temp[]`, and exported `omap4430_data` / `omap4460_data` / `omap4470_data`.
- Dependencies: `ti-thermal.h`, `ti-bandgap.h`, `omap4xxx-bandgap.h`; uses thermal callbacks and CPU cooling registration.
- Integration role: binds SoC generation differences into feature flags: 4430 supports mode/power/clock control with continuous-only mode; 4460/4470 add TALERT, TSHUT, counters, and temperature reporting callback.
- Risks: `omap4470_data` reuses the 4460 register/threshold structures and ADC table, changing only PCB gradient constants; correctness depends on that equivalence holding.
- Study notes: 4460/4470 populate `.report_temperature = ti_thermal_report_sensor_temperature`, so their TALERT IRQ path updates thermal zones asynchronously.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/omap4xxx-bandgap.h`
- Purpose: register/bit/threshold definitions for OMAP4430 and OMAP4460/4470.
- Important symbols: offsets like `OMAP4430_TEMP_SENSOR_CTRL_OFFSET`, `OMAP4460_BGAP_CTRL_OFFSET`; masks for temp-off, EOCZ, thresholds, counters, and status; ADC bounds `13..107` for 4430 and `530..932` for 4460; threshold codes such as `OMAP4460_T_HOT=800`.
- Dependencies: consumed by OMAP4 thermal data tables and generic TI bandgap logic.
- Integration role: hardware constants layer separating SoC-specific register semantics from reusable driver code.
- Risks: comments document tight TRM-based ADC bounds to avoid bogus shutdowns; code using these constants must not extrapolate outside them.
- Study notes: OMAP4470 is implicitly treated as OMAP4460-compatible in this header.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/omap5-thermal-data.c`
- Purpose: OMAP5430 three-sensor data backend for MPU/GPU/CORE.
- Important symbols: three `temp_sensor_registers`, three `temp_sensor_data` descriptors, `omap5430_adc_to_temp[]`, and exported `omap5430_data`.
- Dependencies: `ti-thermal.h`, `ti-bandgap.h`, `omap5xxx-bandgap.h`; hooks thermal exposure/removal, reporting, and CPU cooling only for the CPU domain.
- Integration role: enables the generic TI bandgap driver with feature set `TSHUT_CONFIG | FREEZE_BIT | TALERT | COUNTER_DELAY | HISTORY_BUFFER`.
- Risks: one table/comment mismatch stands out: some entries differ slightly from DRA752/OMAP54xx-like tables, so maintaining exact silicon calibration matters. CORE sensor entry omits PCB slope/constant fields, so defaults come from thermal zone properties.
- Study notes: `sensor_count = 3`; this SoC uses history-buffer registers (`ctrl_dtemp_1/_2`) for trend support.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/omap5xxx-bandgap.h`
- Purpose: OMAP5430 register map and threshold constants.
- Important symbols: per-domain offsets for GPU/MPU/CORE; shared control/status offsets; masks for freeze, hot/cold alert bits, TSHUT thresholds, history-buffer access; ADC bounds `540..945`; per-domain frequency/threshold constants.
- Dependencies: standard bit macros and consumption by `omap5-thermal-data.c`.
- Integration role: immutable hardware description feeding data tables and the generic register RMW helpers.
- Risks: comment typo labels the CORE block as “MPU register offsets”; harmless for build but easy to misread during maintenance.
- Study notes: values are structurally very close to DRA752, which explains why both later use similar feature sets and conversion tables.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-bandgap.c`
- Purpose: main TI SoC bandgap platform driver implementing register access, temperature conversion, IRQ handling, power/clock management, DT binding, and suspend/resume context handling.
- Important symbols: low-level helpers `ti_bandgap_readl/writel`, `RMW_BITS`; temperature path `ti_bandgap_read_temp()`, `ti_bandgap_read_temperature()`, `ti_bandgap_adc_to_mcelsius()`; interval/trend APIs; IRQ handlers `ti_bandgap_talert_irq_handler()` and `ti_bandgap_tshut_irq_handler()`; driver lifecycle `ti_bandgap_probe/remove`; PM helpers `ti_bandgap_save_ctxt()/restore_ctxt()`.
- Dependencies: broad kernel subsystems (`clk`, GPIO, IRQ, OF/platform, CPU PM, runtime PM, reboot) plus local `ti-bandgap.h`; SoC-specific `ti_bandgap_data` objects come from OF match table entries gated by Kconfig.
- Integration role: reusable execution engine driven by per-SoC data tables; exposes sensors/cooling through callbacks stored in `ti_bandgap_data`.
- Risks: `RMW_BITS` depends on masks/offset members being valid for the selected feature set; wrong data tables would silently corrupt unrelated registers. `ti_bandgap_tshut_init()` logs IRQ request failure but always returns `0`, so probe may continue after a failed `request_irq()`. Clock enable/set-rate error handling is permissive in places. Readout correctness on DRA7 relies on the errata triple-read helper.
- Study notes: probe sequence is data driven: build config from DT, power on, set thresholds/counters, enable continuous mode if needed, expose cooling/sensors, then finally enable TALERT IRQs. `soc_no_cpu_notifier` suppresses CPU PM notifier on OMAP4430 due to DTEMP corruption risk.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-bandgap.h`
- Purpose: central ABI/header for the TI bandgap subsystem.
- Important symbols: descriptor structs `temp_sensor_registers`, `temp_sensor_data`, `temp_sensor_regval`, `ti_temp_sensor`, `ti_bandgap`, `ti_bandgap_data`; feature bits `TI_BANDGAP_FEATURE_*` and predicate macro `TI_BANDGAP_HAS`.
- Dependencies: kernel core types, PM headers, `gpio_desc` forward declaration; SoC-specific exported `*_data` symbols are conditionally declared by Kconfig.
- Integration role: contract between generic driver code, SoC data tables, and thermal glue.
- Risks: many fields are optional depending on features; users must respect `TI_BANDGAP_HAS()` before dereferencing/register programming. The flexible-array `sensors[]` means config objects must be defined with correct trailing initializers.
- Study notes: header comments are strong guidance for how the data model is intended to scale across SoC revisions.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-thermal-common.c`
- Purpose: bridges TI bandgap sensors into Linux thermal zones and optional CPU cooling.
- Important symbols: `struct ti_thermal_data`; worker `ti_thermal_work`; temperature computation `__ti_thermal_get_temp()` using `ti_thermal_hotspot_temperature()`; trend callback `__ti_thermal_get_trend()`; exported hooks `ti_thermal_expose_sensor()`, `ti_thermal_remove_sensor()`, `ti_thermal_report_sensor_temperature()`, `ti_thermal_register_cpu_cooling()`, `ti_thermal_unregister_cpu_cooling()`.
- Dependencies: thermal core, cpufreq/cpu cooling, workqueues, OF, local `ti-thermal.h`, `ti-bandgap.h`, and shared `thermal_hwmon.h`.
- Integration role: the generic thermal-facing side used by `ti_bandgap_data` callbacks from SoC tables and `ti-bandgap.c`.
- Risks: `ti_thermal_report_sensor_temperature()` blindly schedules work on stored sensor data; if data lifecycle were wrong this would be fragile. CPU cooling assumes CPU0 policy via `cpufreq_cpu_get(0)`. `ti_thermal_remove_sensor()` only unregisters zones if `our_zone` is set, but this file never sets it in the visible code path.
- Study notes: if a `"pcb"` thermal zone exists, readings are converted from sensor temperature to hotspot estimate using per-SoC slope/constant values; otherwise thermal zone slope/offset defaults are used.

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-thermal.h`
- Purpose: small shared header for TI thermal constants and callback declarations.
- Important symbols: PCB gradient constants for OMAP4430/4460/4470/5430 and DRA752; trip-point constants `OMAP_TRIP_*`; `FAST_TEMP_MONITORING_RATE`; conditional prototypes/stubs for `ti_thermal_*` functions.
- Dependencies: includes `ti-bandgap.h`; compile-time behavior depends on `CONFIG_TI_THERMAL`.
- Integration role: lets low-level data tables reference thermal callbacks even when the thermal glue is disabled, via inline no-op stubs.
- Risks: DRA752 gradient constant naming implies a single shared calibration across all DRA752 domains; if domains differ, this abstraction is too coarse.
- Study notes: the stubbed-out callbacks mean `ti-bandgap.c` can still compile and probe without the generic thermal framework layer.

## `sources/bpf-next/drivers/thermal/uniphier_thermal.c`
- Purpose: Socionext UniPhier thermal driver using syscon/regmap-backed sensor blocks and thermal-of registration.
- Important symbols: register definitions for PVT control, alert setup, TMOD/TMODCOEF; `struct uniphier_tm_soc_data`, `struct uniphier_tm_dev`; init/enable/disable helpers; temp read callback `uniphier_tm_get_temp()`; IRQ pair `uniphier_tm_alarm_irq()` / thread; trip walker callback `uniphier_tm_trip_walk_cb()`; OF match table for PXS2/LD20/PXS3/NX1.
- Dependencies: regmap/syscon, platform/OF, thermal core. Uses `thermal_zone_for_each_trip()` from the thermal trip helper file.
- Integration role: reads critical and alert trips from the registered thermal zone, programs up to three hardware alert channels, and updates the thermal zone on alarms.
- Risks: `alert_en` has only three slots and `uniphier_tm_trip_walk_cb()` increments `index` without a visible bound check, so too many configured trips could overflow the array/register programming scheme. Probe only validates that a critical trip exists and is `<= 120C`.
- Study notes: calibration comes either from non-zero `TMODCOEF` or fallback DT property `socionext,tmod-calibration`; temperature is sign-extended from a 9-bit TMOD field.

## `sources/bpf-next/drivers/thunderbolt/Kconfig`
- Purpose: Kconfig entry point for the Thunderbolt/USB4 subsystem and related optional tooling/tests.
- Important configuration: top-level `USB4` tristate; optional dangerous knobs `USB4_DEBUGFS_WRITE` and `USB4_DEBUGFS_MARGINING`; test options `USB4_KUNIT_TEST` and `USB4_DMA_TEST`.
- Dependencies: base driver depends on `PCI` and selects crypto/hash/nvmem support; debugfs margining depends on both `DEBUG_FS` and write-enabled debugfs.
- Integration role: determines whether the main `thunderbolt` module, debugfs write paths, margining support, unit tests, and DMA test module are built.
- Risks: both debugfs write and margining options are explicitly marked dangerous and unsuitable for production/distro kernels; they expose hardware control surfaces.
- Study notes: help text positions this as unified support for both legacy Thunderbolt and USB4.

## `sources/bpf-next/drivers/thunderbolt/Makefile`
- Purpose: build composition for the Thunderbolt/USB4 driver stack.
- Important configuration: `obj-${CONFIG_USB4} := thunderbolt.o`; many core objects are always linked into `thunderbolt.o`, while `acpi.o`, `debugfs.o`, and `test.o` are conditional; separate `thunderbolt_dma_test.o` is built for `CONFIG_USB4_DMA_TEST`.
- Dependencies: Kconfig flags `CONFIG_USB4`, `CONFIG_ACPI`, `CONFIG_DEBUG_FS`, `CONFIG_USB4_KUNIT_TEST`, `CONFIG_USB4_DMA_TEST`.
- Integration role: shows architectural decomposition: NHI/control/path/tunnel/domain/USB4/retimer/quirks/CLx are peer modules within one driver.
- Risks: `ccflags-y := -I$(src)` means local include layout is assumed across all objects; test build disables structleak plugin specifically for `test.o`.
- Study notes: this list is a useful map of subsystem boundaries even without opening the rest of the driver.

## `sources/bpf-next/drivers/thunderbolt/acpi.c`
- Purpose: ACPI integration for Thunderbolt/USB4, including device-link creation, native-control policy queries, retimer power control via `_DSM`, and ACPI companion matching.
- Important symbols: `tb_acpi_add_links()`, `tb_acpi_is_native()`, tunneling policy helpers (`tb_acpi_may_tunnel_*`, `tb_acpi_is_xdomain_allowed()`), retimer power helpers `tb_acpi_power_on_retimers()` / `_off_`, ACPI bus hooks `tb_acpi_find_companion()` / `tb_acpi_setup()`, registration via `tb_acpi_init()/exit()`.
- Dependencies: ACPI, runtime PM, and Thunderbolt core types from `tb.h`; uses ACPI `_DSM` GUID `e0053122-795b-4122-8a5e-57be1d26acb3` for retimer online state.
- Integration role: lets the Thunderbolt driver align Linux device hierarchy with firmware objects and obey platform policy on native control and tunneling.
- Risks: `tb_acpi_add_link()` compares referenced `fwnode` identity exactly; mismatched firmware references silently skip links. Retimer power control returns `-EBUSY` when the port is in non-USB4/TBT mode, so callers must treat that as a legitimate state rather than a hard failure.
- Study notes: companion lookup mirrors USB4 topology: host router `_ADR==0`, downstream ports under it, device routers under DFPs, and USB4 port devices matched by their adapter numbers.

## `sources/bpf-next/drivers/thunderbolt/cap.c`
- Purpose: capability-list traversal helpers for Thunderbolt switch and port configuration spaces.
- Important symbols: `tb_port_next_cap()`, `tb_port_find_cap()`, `tb_switch_next_cap()`, `tb_switch_find_cap()`, `tb_switch_find_vse_cap()`, plus legacy helpers `tb_port_enable_tmu()` and `tb_port_dummy_read()`.
- Dependencies: `tb.h`; uses low-level `tb_port_read`, `tb_sw_read`, `tb_sw_write`, and switch-family predicates such as `tb_switch_is_light_ridge()`.
- Integration role: shared discovery layer used by higher-level code to locate PHY/TMU/VSE/USB4 capabilities before reading or programming them.
- Risks: legacy Light Ridge/Eagle Ridge require temporary TMU-access enablement and a post-walk dummy read to avoid stale data; missing those quirks would corrupt capability parsing. Unknown switch capability IDs return `-EINVAL`.
- Study notes: switch VSE headers can be short or long form; traversal handles both by inspecting `extended_short.length`.

## `sources/bpf-next/drivers/thunderbolt/clx.c`
- Purpose: manages high-speed lane low-power states (`CL0s`, `CL1`, `CL2`) on supported routers and ports.
- Important symbols: module param `clx_enabled`; helpers around `LANE_ADP_CS_*` and PMS bits; support checks `tb_port_clx_supported()` and `tb_switch_clx_is_supported()`; public flows `tb_switch_clx_init()`, `tb_switch_clx_enable()`, `tb_switch_clx_disable()`, `tb_port_clx_is_enabled()`.
- Dependencies: `tb.h`; also depends on USB4- and LC-specific helpers like `usb4_port_clx_supported()` and `tb_lc_is_clx_supported()`.
- Integration role: policy/mechanism layer that negotiates CL state enablement on both sides of a link, handles Titan Ridge-specific objections, and updates `sw->clx`.
- Risks: enable path is multi-step and partially transactional; failures after enabling upstream port attempt rollback but still depend on hardware writes succeeding. CL2 is explicitly limited to USB4 v2 routers. Function `tb_port_clx()` initializes `ret` from a config read and then ORs bitmasks into it, which relies on successful read semantics but is somewhat non-obvious.
- Study notes: CLx is suppressed for xdomain links, dual unbonded single-lane links, certain pre-Alder Lake Intel platforms, and devices with `QUIRK_NO_CLX`.

## `sources/bpf-next/drivers/thunderbolt/ctl.c`
- Purpose: implementation of the Thunderbolt control channel: packet allocation, TX/RX rings, request queueing, synchronous/asynchronous config transactions, event dispatch, CRC validation, and protocol-specific error handling.
- Important symbols: `struct tb_ctl`; request lifecycle helpers `tb_cfg_request_alloc/get/put`, enqueue/dequeue/find, `tb_cfg_request()` and `tb_cfg_request_sync()`; packet helpers `tb_ctl_tx()`, RX callback `tb_ctl_rx_callback()`; config operations `tb_cfg_read_raw()`, `tb_cfg_write_raw()`, `tb_cfg_read()`, `tb_cfg_write()`, `tb_cfg_reset()`, `tb_cfg_ack_notification()`, `tb_cfg_ack_plug()`, `tb_cfg_get_upstream_port()`.
- Dependencies: rings/NHI/messages from `ctl.h` and deeper Thunderbolt core, CRC32C, DMA pool, workqueues, tracing via `CREATE_TRACE_POINTS` and `trace.h`.
- Integration role: protocol engine underneath most Thunderbolt router/switch configuration access and hotplug/event processing.
- Risks: RX dispatch accepts any `TB_CFG_PKG_ERROR` as a request match in `tb_cfg_match()`, so correctness relies on later parsing and per-request context. `tb_cfg_request_cancel()` uses a global waitqueue and flag choreography that is subtle under races. Timeout retry loops are fixed at `TB_CTL_RETRIES=4` with small sleep windows. `tb_ctl_stop()` warns but then drops the request queue wholesale.
- Study notes: control payloads are big-endian on the wire; code converts with `cpu_to_be32_array()`/`be32_to_cpu_array()` and appends a CRC over the payload only.

## `sources/bpf-next/drivers/thunderbolt/ctl.h`
- Purpose: public header for the control-channel subsystem and config request API.
- Important symbols: opaque `struct tb_ctl`; callback type `event_cb`; `struct tb_cfg_result`, `struct ctl_pkg`, `struct tb_cfg_request`; helper inlines `tb_cfg_get_route()` and `tb_cfg_make_header()`; prototypes for control channel lifecycle and config read/write/reset/ack APIs.
- Dependencies: `kref`, userspace-visible `linux/thunderbolt.h`, local `nhi.h` and `tb_msgs.h`.
- Integration role: contract consumed by the rest of the Thunderbolt driver for serialized config transactions and event handling.
- Risks: `tb_cfg_request` is intentionally generic; callers must provide correct `match`/`copy` hooks and response sizing, or memory/protocol handling will break. `tb_cfg_make_header()` warns on route overflow because `route_hi` is not full 32 bits.
- Study notes: `result.err` convention is tri-state: negative errno for transport/internal failure, `0` success, `1` Thunderbolt protocol error with `tb_error` populated.

## `sources/bpf-next/drivers/thunderbolt/debugfs.c`
- Purpose: debugfs surface for Thunderbolt/USB4 routers, ports, paths, counters, sideband registers, retimers, services, and optional USB4 lane margining controls/results.
- Important symbols: generic file-op macros `DEBUGFS_ATTR_*`; register dump/write helpers for switch/port/path/counter spaces; sideband register descriptors `port_sb_regs[]` and `retimer_sb_regs[]`; large optional `struct tb_margining` and its debugfs files; top-level init/remove functions for switches, xdomains, services, retimers, and global root.
- Dependencies: debugfs, PM runtime, usercopy helpers, Thunderbolt core, `sb_regs.h`; write paths are compiled only with `CONFIG_USB4_DEBUGFS_WRITE`, margining paths only with `CONFIG_USB4_DEBUGFS_MARGINING`.
- Integration role: operator/developer tooling layer exposing low-level config and signal-integrity instrumentation that the normal runtime path does not expose.
- Risks: intentionally dangerous write interfaces taint the kernel and permit direct hardware mutation. Parsing is line-oriented and forgiving, so malformed user input can partially apply writes before failure. Margining code temporarily disables CLx and drives hardware tests; misuse can disrupt links. `sb_regs_write()` appears to compare `bytes_read` against `sb_regs->size` instead of the matched register’s size, which would be a visible bug if sizes differ.
- Study notes: dump formats are structured for round-tripping with the write paths (`offset ... value` style). Margining support tracks both hardware and software modes, BER contour selection, lane selection, eye selection for Gen4, and result decoding into human-readable units.
