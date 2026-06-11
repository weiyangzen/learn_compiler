## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_rfim.c`
Exposes Intel processor RFIM controls to sysfs under `fivr`, `dlvr`, and `dvfs`, translating attribute names to MMIO bitfields or mailbox commands via `proc_thermal_rfim_add()/remove()`. Key pieces are `struct mmio_reg`, `struct mapping_table`, the `RFIM_SHOW/RFIM_STORE` generators, and per-platform tables like `lnl_dlvr_mmio_regs`; dependencies are PCI MMIO, sysfs, and helper mailboxes from `processor_thermal_device.h`, with notable risks from module-global state (`dlvr_mapping`, `dlvr_mmio_regs_table`, `ddr_data_rate_reg`) shared across devices and loose mapped-string parsing.

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_soc_slider.c`
Implements a platform-profile-backed “SoC Power Slider” by reading/writing MMIO register `0x5B38`, mapping platform profiles to firmware slider values and optional offset behavior. Important symbols are `slider_values[]`, `slider_balance`/`slider_offset` module params, `set_soc_power_profile()`, and `devm_platform_profile_register()`; study the balance-param flow and suspend path because `slider_def_balance_get()` reports `slider_values[]` while the setter updates `slider_balanced_param`, and suspend state is kept in one module-global `soc_slider_save`.

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_wt_hint.c`
Provides workload-type prediction hints from firmware to userspace through sysfs plus interrupt-driven notification helpers `proc_thermal_check_wt_intr()` and `proc_thermal_wt_intr_callback()`. It depends on MMIO status at `SOC_WT_RES_INT_STATUS_OFFSET`, mailbox interrupt configuration, and sysfs visibility rules keyed by PCI IDs; risks are the heavy use of module-global enable/delay flags across devices and asymmetric cleanup, since remove disables only the normal hint interrupt path, not the slow-hint path.

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_wt_req.c`
Exports a `workload_request` sysfs group so userspace can read supported workload strings and push a requested workload type through the processor thermal mailbox. Core symbols are `workload_types[]`, `workload_type_store()/show()`, and mailbox command constants from `processor_thermal_device.h`; study error handling because mailbox failures return `false` in `ssize_t` paths and `workload_req_created` is a module-global flag rather than per-device state.

## `sources/bpf-next/drivers/thermal/intel/intel_bxt_pmic_thermal.c`
Maps Broxton PMIC thermal IRQ bits to named thermal zones (`STR0`..`STR3`) and refreshes those zones when PMIC registers indicate trip activity. The design is table-driven through `trip_config_map`, `thermal_irq_map`, and `pmic_thermal_data`, with dependencies on the Intel SoC PMIC regmap/IRQ framework and the thermal core; study the interrupt handler’s register-walk logic and hardcoded thermal-zone name lookup because the event-status read is only used to trigger updates, not to differentiate trip direction.

## `sources/bpf-next/drivers/thermal/intel/intel_hfi.c`
Implements Intel HFI table management: parse CPUID capabilities, allocate per-package HFI instances, copy hardware tables on package thermal interrupts, and publish CPU capability updates through thermal netlink. Important symbols are `struct hfi_instance`, `struct hfi_features`, `intel_hfi_online()/offline()`, `intel_hfi_process_event()`, and the thermal notifier/syscore hooks; dependencies span CPUID/MSRs, topology, workqueues, and `thermal_genl_*`, and the main study points are package-scoped locking/lifecycle plus the allocation/free calls that pass `nr_table_pages` instead of an obvious byte count.

## `sources/bpf-next/drivers/thermal/intel/intel_hfi.h`
Small interface header that turns HFI support into no-op inline stubs unless `CONFIG_INTEL_HFI_THERMAL` is enabled. Its integration role is to let interrupt/hotplug code call `intel_hfi_*()` unconditionally; there is little logic here beyond the config gate, so study it mainly as the contract surface for `therm_throt.c`.

## `sources/bpf-next/drivers/thermal/intel/intel_pch_thermal.c`
PCI driver for Intel PCH thermal sensors: it maps MMIO, enables the sensor if BIOS did not, derives critical/hot/passive trips from hardware or ACPI, and registers a thermal zone per PCH family. Key symbols include the WPT register definitions, `GET_WPT_TEMP()/GET_PCH_TEMP()`, `pch_wpt_add_acpi_psv_trip()`, and the suspend/resume hooks; risks are long blocking behavior in `suspend_noirq()` while waiting for cooling and dependence on BIOS lock bits and hardware-programmed threshold registers.

## `sources/bpf-next/drivers/thermal/intel/intel_powerclamp.c`
Implements package-level idle injection as a thermal cooling device, using package C-state residency counters to calibrate and modulate injected idle windows. Important knobs are module params `duration`, `cpumask`, `max_idle`, `window_size`, global `powerclamp_data`, and the idle-inject callbacks; dependencies are x86 MWAIT/MSRs, the idle-inject subsystem, thermal cooling devices, and debugfs, with study focus on runtime calibration heuristics and several parameter/error paths that are subtle because cpumask allocation and clamping state are globally serialized.

## `sources/bpf-next/drivers/thermal/intel/intel_quark_dts_thermal.c`
Quark DTS thermal driver built on IOSF MBI, exposing one thermal zone with critical/hot trips and optional trip reprogramming if the DTS lock bit allows it. Core pieces are `soc_sensor_entry`, IOSF register helpers like `soc_dts_enable()/disable()`, `get_trip_temp()/update_trip_temp()`, and the `quark_dts` zone registration; the main study note is units, because the code appears to manipulate temperatures in plain degrees while the thermal core usually expects millidegrees.

## `sources/bpf-next/drivers/thermal/intel/intel_soc_dts_iosf.c`
Shared IOSF-based SoC DTS implementation for Intel SoCs: programs trips, reads temperatures from PMC sideband registers, registers `soc_dtsN` zones, and handles trip interrupts by clearing sticky bits and updating zones. Important symbols are `intel_soc_dts_iosf_init()/exit()`, `update_trip_temp()`, `intel_soc_dts_iosf_interrupt_handler()`, and `struct intel_soc_dts_sensors`; dependencies are IOSF MBI, Intel TCC (`intel_tcc_get_tjmax()`), and the thermal core, and a key risk is the restore path in `update_trip_temp()` where `store_te_out` is written back through the PTMC register path.

## `sources/bpf-next/drivers/thermal/intel/intel_soc_dts_iosf.h`
Header for the shared SoC DTS IOSF driver, defining sensor counts, interrupt type enum, and the `intel_soc_dts_sensors`/`intel_soc_dts_sensor_entry` data structures. Its integration role is to let front-end drivers like `intel_soc_dts_thermal.c` instantiate the common IOSF thermal logic; study it as the ABI between the interrupt front-end and the shared sensor backend.

## `sources/bpf-next/drivers/thermal/intel/intel_soc_dts_thermal.c`
Thin platform front-end for the IOSF SoC DTS backend on Silvermont/Bay Trail systems, optionally wiring a fixed APIC/GSI interrupt to the shared handler. It mainly calls `intel_soc_dts_iosf_init(INTEL_SOC_DTS_INTERRUPT_APIC, true, crit_offset)`, registers threaded IRQs, and falls back to polling if IRQ setup fails; risks are minimal here, but the coupling to ACPI GSI semantics and fixed interrupt number `86` is the main hardware-specific study point.

## `sources/bpf-next/drivers/thermal/intel/intel_tcc.c`
Library of Intel TCC helpers: CPU-model-specific masks, TjMax lookup, TCC offset get/set, and core/package temperature reads from architectural MSRs. Important symbols are `struct temp_masks`, `intel_tcc_cpu_ids[]`, `intel_tcc_get_tjmax()`, `intel_tcc_get_offset()`, `intel_tcc_set_offset()`, and `intel_tcc_get_temp()`; dependencies are x86 CPU-ID matching and MSR access, and the main maintenance risk is the long model-to-mask table that must stay aligned with new CPU families.

## `sources/bpf-next/drivers/thermal/intel/intel_tcc_cooling.c`
Wraps the TCC offset library as a thermal cooling device named `"TCC Offset"` for supported Intel CPUs with a programmable, unlocked TCC offset. Integration is straightforward through `thermal_cooling_device_register()` and the `intel_tcc_*` APIs, with CPU gating via `tcc_ids[]`; study the narrow allowlist and the assumption that a single global cooling device is sufficient for the machine.

## `sources/bpf-next/drivers/thermal/intel/therm_throt.c`
Central x86 thermal interrupt handling: clears MSR status bits, tracks per-CPU core/package throttle and power-limit events, exposes sysfs counters, and fans out threshold/HFI notifications to other thermal drivers. Key pieces are `struct thermal_state`, `therm_throt_process()`, `intel_thermal_interrupt()`, `intel_init_thermal()`, global callback hooks from `thermal_interrupt.h`, and the HFI hotplug integration; risks are the complexity of per-CPU delayed work/state transitions and the heuristic logging/rate-limiting logic, especially around hotplug and APIC vector masking.

## `sources/bpf-next/drivers/thermal/intel/thermal_interrupt.h`
Common header for x86 thermal interrupt integration, exporting callback hooks, HWP notification, and `thermal_clear_package_intr_status()`. It is purely an interface surface used by `therm_throt.c`, `intel_hfi.c`, and package-threshold drivers; study it as the shared contract rather than as an implementation unit.

## `sources/bpf-next/drivers/thermal/intel/x86_pkg_temp_thermal.c`
Implements package-threshold thermal zones using `MSR_IA32_PACKAGE_THERM_INTERRUPT`, with one zone per logical die/package, delayed notification work, and CPU-hotplug-aware retargeting. Important symbols are `struct zone_device`, `pkg_temp_thermal_device_add()`, `pkg_thermal_notify()`, trip init via CPUID leaf 6, and the exported callback registration into `platform_thermal_package_notify`; dependencies include Intel TCC, MSRs, thermal core, debugfs, and CPU hotplug, with study focus on raw-spinlock plus mutex coordination during package CPU removal and deferred work rescheduling.

## `sources/bpf-next/drivers/thermal/k3_bandgap.c`
TI K3 bandgap driver for AM654-class VTM hardware, reading raw ADC codes, applying a fixed lookup table, and registering one OF thermal zone per sensor. Core symbols are `k3_adc_to_temp[]`, `vtm_get_best_value()` for the errata workaround, `k3_bgp_read_temp()`, and runtime-PM-managed probe/remove; risks are hard dependence on the fixed ADC range/table and the assumption that averaging the two closest of three reads is sufficient to hide the hardware erratum.

## `sources/bpf-next/drivers/thermal/k3_j72xx_bandgap.c`
More advanced TI J72xx VTM driver with polynomial/efuse-derived temperature tables, optional errata i2128 workaround, per-sensor registration, and hardware TSHUT threshold programming. Important symbols are the table-build helpers (`init_table()`, `prep_lookup_table()`), `derived_table`, `get_efuse_values()`, `k3_j72xx_bandgap_init_hw()`, and PM hooks; dependencies include multiple MMIO regions, runtime PM, OF match data, and hwmon sysfs, with study points around the global `derived_table` shared across devices and the sensor-0-driven table initialization flow.

## `sources/bpf-next/drivers/thermal/khadas_mcu_fan.c`
Simple cooling-device driver that maps thermal cooling states `0..3` to Khadas MCU fan levels through regmap writes. Key pieces are `khadas_mcu_fan_set_level()`, the `thermal_cooling_device_ops`, and PM/shutdown handlers that force the fan off then restore the cached level; the main risk is state drift because the driver never reads the hardware’s initial level and trusts its local cache.

## `sources/bpf-next/drivers/thermal/kirkwood_thermal.c`
Minimal Marvell Kirkwood temperature sensor driver: read one register, validate the sample bit, convert with a documented linear formula, and expose a tripless thermal zone. Dependencies are just OF resource mapping and the thermal core; study notes are that it has no trip programming or interrupt path and returns `-EIO` if the valid bit is clear.

## `sources/bpf-next/drivers/thermal/loongson2_thermal.c`
Loongson-2 thermal driver that supports 2K1000 and 2K2000 variants, offers OF thermal zone registration, interrupt-driven updates, and low/high trip programming through device registers. Important symbols are `loongson2_thermal_chip_data`, the per-SoC `get_temp` callbacks, `loongson2_thermal_set_trips()`, and IRQ thread handling; notable risks are suspicious threshold clamping in `loongson2_thermal_set()` and non-obvious thermal-zone registration retry logic across sensor selector indices.

## `sources/bpf-next/drivers/thermal/max77620_thermal.c`
Max77620 PMIC “thermal” driver that infers die temperature from two alarm status bits rather than reading a real temperature sensor and reports coarse values of 100C/120C/140C. Integration is through parent regmap access, OF thermal zone registration, and two shared IRQs that log warnings and refresh the zone; the main study note is that this is threshold-state reporting, not continuous temperature measurement.

## `sources/bpf-next/drivers/thermal/mediatek/Kconfig`
Defines the MediaTek thermal driver menu and feature toggles for AUXADC thermal, LVTS thermal, and LVTS debugfs. Integration is purely build-time: `MTK_THERMAL` gates the subtree, `MTK_SOC_THERMAL` and `MTK_LVTS_THERMAL` drive object selection, and dependencies are `THERMAL_OF`, `HAS_IOMEM`, and `DEBUG_FS`.

## `sources/bpf-next/drivers/thermal/mediatek/Makefile`
Build glue that maps `CONFIG_MTK_SOC_THERMAL` to `auxadc_thermal.o` and `CONFIG_MTK_LVTS_THERMAL` to `lvts_thermal.o`. Study this mainly to understand which Kconfig symbols pull in which driver objects; there is no runtime logic here.

## `sources/bpf-next/drivers/thermal/mediatek/auxadc_thermal.c`
Large MediaTek AUXADC-based thermal driver family covering multiple SoCs via per-chip `mtk_thermal_data` tables, efuse calibration extraction, bank/controller programming, and a single OF thermal zone that reports the maximum bank temperature. Important symbols are the SoC config tables, `raw_to_mcelsius_v1/v2/v3()`, `mtk_thermal_init_bank()`, `mtk_thermal_get_calibration_data()`, and the AUXADC/APMIXED register plumbing; dependencies include DT phandles to `mediatek,auxadc` and `mediatek,apmixedsys`, clocks, reset, nvmem, and thermal hwmon, with main risks around silent fallback to default calibration values, bank-switch synchronization, and manual `of_iomap()` mappings that are not obviously paired with explicit unmap paths.
