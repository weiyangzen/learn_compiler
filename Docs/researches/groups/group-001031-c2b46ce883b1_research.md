## `sources/bpf-next/drivers/acpi/battery.c`
- ACPI battery platform driver that translates firmware methods (`_STA`, `_BIF`/`_BIX`, `_BST`, `_BTP`) into the Linux `power_supply` model; it also exports a small hook API so other drivers can add/remove battery-specific sysfs behavior.
- Key pieces are `struct acpi_battery`, the `state_offsets`/`info_offsets`/`extended_info_offsets` tables plus `extract_package()`, quirk flags (`PERCENTAGE_CAPACITY`, `THINKPAD_MAH`, `DEGRADED_FULL_CHARGE`), and property tables that switch between charge-based vs energy-based reporting depending on `power_unit`.
- Integration/risk notes: probe/update path is `acpi_battery_update_retry()` -> info/state fetch -> `sysfs_add_battery()` -> ACPI notify/PM notifier; code is heavily firmware-quirk driven, unit changes can force unregister/re-register of the power supply, and global hook lists plus hotplug/remove paths make ordering/locking correctness important.

## `sources/bpf-next/drivers/acpi/bgrt.c`
- Minimal BGRT support: parses the ACPI Boot Graphics Resource Table through `acpi_parse_bgrt()`, maps the boot logo image memory, and exposes metadata plus a binary `image` file under an `acpi/bgrt` kobject.
- Important symbols are the `BGRT_SHOW()` macro-generated attributes, `bin_attr_image`, and globals from `linux/efi-bgrt.h` such as `bgrt_tab` and `bgrt_image_size`.
- Integration/risk notes: depends on `acpi_kobj` from ACPI core and EFI BGRT parsing; there is only init-time setup here, so failures just suppress exposure, and there is no teardown path visible for the mapped image because this is effectively boot-lifetime state.

## `sources/bpf-next/drivers/acpi/bus.c`
- Core ACPI bus implementation: status evaluation, private-data attachment, `_OSC` negotiation, ACPI/OF matching, device notify plumbing, bus registration, and global ACPI initialization sequencing.
- Key symbols include `acpi_bus_get_status*()`, `_OSC` helpers (`acpi_eval_osc()`, `acpi_run_osc()`, `acpi_osc_handshake()`), match helpers (`acpi_companion_match()`, `acpi_match_device()`, `acpi_device_get_match_data()`), notify handlers, and init entry points (`acpi_early_init()`, `acpi_subsystem_init()`, `acpi_init()`).
- Integration/risk notes: this file is the hub for many later ACPI drivers, exporting `acpi_root_dir`/`acpi_kobj` and platform capability booleans; ordering is critical around table load, EC setup, `_OSC`, and bus registration, while failures in `_OSC` or device-status sanitization quietly reduce functionality rather than hard-failing the bus.

## `sources/bpf-next/drivers/acpi/button.c`
- ACPI button driver for power, sleep, and lid devices; it exposes lid state via legacy procfs, reports input events through the input subsystem, and applies DMI-configured lid quirks plus a configurable initial lid-state policy.
- Important symbols are `struct acpi_button`, `acpi_lid_evaluate_state()`, `acpi_lid_notify_state()`, `lid_init_state`, `lid_report_interval`, and the probe path that selects behavior from ACPI HIDs and installs either fixed-event or notify handlers.
- Integration/risk notes: lid handling explicitly compensates for firmware that misses or misreports open/close transitions, but the code assumes a single interesting lid device, uses global procfs state, and there is a visible install/remove asymmetry for non-fixed notify handlers (`ACPI_ALL_NOTIFY` vs `ACPI_DEVICE_NOTIFY`) worth checking during study.

## `sources/bpf-next/drivers/acpi/container.c`
- ACPI generic container support: registers an ACPI scan handler for container/root-bridge style IDs and, when `CONFIG_ACPI_CONTAINER` is enabled, creates `container_dev` instances with offline/hotplug behavior.
- Key pieces are `container_device_ids`, `container_device_attach()/detach()`, `acpi_container_offline()` using `acpi_dev_for_each_child()`, and the `acpi_scan_handler` configuration with `demand_offline` and `notify_online`.
- Integration/risk notes: behavior is configuration-dependent; with container support enabled it bridges ACPI namespace objects into the generic container subsystem, while the offline decision only inspects child ACPI devices visible here and skips dock stations.

## `sources/bpf-next/drivers/acpi/cppc_acpi.c`
- Large CPPC backend for cpufreq/performance control: parses per-CPU `_CPC` and `_PSD`, supports PCC/SystemMemory/SystemIO/FFH register access, exposes per-CPU sysfs data, and exports the public get/set APIs used by higher-level frequency/performance code.
- Important symbols are `struct cppc_pcc_data`, per-CPU `cpc_desc_ptr`, `send_pcc_cmd()` plus PCC batching/ownership logic, `acpi_cppc_processor_probe()`, `cpc_read()/cpc_write()`, and exported helpers like `cppc_get_perf_caps()`, `cppc_set_perf()`, `cppc_set_epp()`, `cppc_perf_to_khz()`.
- Integration/risk notes: this file depends on ACPI `_OSC` capability acks from `bus.c`, PCC mailbox infrastructure, and CPU topology/cpufreq; the most delicate area is PCC concurrency and batching, and `cppc_set_perf()` visibly ignores `cpc_write()` return values for individual register writes before ringing the doorbell, which is a notable correctness risk.

## `sources/bpf-next/drivers/acpi/debugfs.c`
- Tiny init-only bridge that creates `/sys/kernel/debug/acpi` and exports the resulting `acpi_debugfs_dir` for other ACPI code.
- Important symbol is `acpi_debugfs_dir`; `acpi_debugfs_init()` is called from ACPI core init.
- Integration/risk notes: there is no error handling or teardown here, so users of the exported dentry need to tolerate a `NULL` root and lifetime is effectively the system lifetime.

## `sources/bpf-next/drivers/acpi/device_pm.c`
- Core ACPI device power-management layer: interprets `_PSC`, `_PSx`, `_SxD`, `_SxW`, `_S0W`, power resources, wake GPEs, and then exposes generic runtime/system PM hooks through `acpi_general_pm_domain`.
- Important symbols are `acpi_device_get_power()`, `acpi_device_set_power()`, `acpi_bus_init_power()`, wakeup helpers (`acpi_add_pm_notifier()`, `acpi_pm_set_device_wakeup()`), PM-domain attach/detach (`acpi_dev_pm_attach()/detach()`), and the many `acpi_subsys_*` callbacks.
- Integration/risk notes: this is the glue between ACPI firmware policy and the kernel PM core; behavior is heavily method- and flag-dependent, only the first physical node of a shared companion gets the generic domain, and missing/incorrect firmware methods can silently force fallback assumptions like treating unknown state as D0.

## `sources/bpf-next/drivers/acpi/device_sysfs.c`
- Builds ACPI device sysfs/uevent surface: modalias generation, common attributes (`hid`, `cid`, `path`, `status`, power state, `eject`, etc.), and recursive exposure of non-device ACPI data subnodes as kobjects.
- Important pieces are `create_pnp_modalias()`, `create_of_modalias()`, `__acpi_device_uevent_modalias()`, `acpi_show_attr()` visibility filtering, `_STR` UTF-16 conversion in `description_show()`, and the `acpi_data_node` kobject type.
- Integration/risk notes: this code feeds userspace autoloading and inspection, depends on companion matching rules from `bus.c`, and is careful to suppress attributes when firmware objects are absent; study the modalias truncation/error paths and the recursive subnode lifetime handling during attach/remove.

## `sources/bpf-next/drivers/acpi/dock.c`
- ACPI dock station driver that tracks dock stations and dependent devices, executes docking methods (`_DCK`, `_LCK`, `_EJ0`), emits sysfs/uevents, and forwards hotplug/fixup callbacks to dependent ACPI devices.
- Important symbols are `struct dock_station`, the dependent-device list helpers, `dock_notify()`, `handle_eject_request()`, `hotplug_dock_devices()`, and `acpi_dock_add()` which creates a `platform_device` named `dock` with dock-specific sysfs files.
- Integration/risk notes: it relies on ACPI hotplug context callbacks stored in `adev->hp`, uses `acpi_bus_scan()`/`acpi_bus_trim()` for enumeration changes, and visible state management is mostly list/global-flag based with little local locking, so event ordering and external serialization matter.

## `sources/bpf-next/drivers/acpi/dptf/Kconfig`
- Defines the `ACPI_DPTF` menu on `X86` and two child tristates: `DPTF_POWER` and `DPTF_PCH_FIVR`, both defaulting to modules.
- Configuration meaning is explicit in help text: `DPTF_POWER` exposes platform/battery power telemetry participants, while `DPTF_PCH_FIVR` exposes PCH FIVR frequency controls.
- Integration/study note: this file is the build-time gate for the DPTF subtree; only these two participant drivers are visible in this prompt.

## `sources/bpf-next/drivers/acpi/dptf/Makefile`
- Simple build glue: `CONFIG_DPTF_POWER` builds `dptf_power.o`; `CONFIG_DPTF_PCH_FIVR` builds `dptf_pch_fivr.o`.
- There is no composite object or shared helper here; each participant driver is standalone.
- Study note: link structure matches the Kconfig split exactly, so any shared behavior between the drivers is firmware convention rather than shared code in this subset.

## `sources/bpf-next/drivers/acpi/dptf/dptf_pch_fivr.c`
- DPTF participant driver for PCH FIVR controls; it validates `PTYP == 0x05`, then exposes a sysfs group for reading/writing ACPI method-backed FIVR switching-frequency properties.
- Important symbols are `struct pch_fivr_resp`, `pch_fivr_read()` using `acpi_extract_package()` on `status/result`, macro-generated sysfs handlers for `GFC0/GFC1/GEMI/GFCS/GFFS` and `RFC0/RFC1`, and the ACPI ID table for multiple `INTC10xx` devices.
- Integration/risk notes: it is a thin ACPI-method wrapper with little policy, depends on `platform_device` + ACPI companion binding, and uses generic `sprintf`/coarse error returns, so attribute formatting and diagnostic fidelity are minimal.

## `sources/bpf-next/drivers/acpi/dptf/dptf_power.c`
- DPTF power/battery participant driver that maps ACPI integer methods to sysfs attributes and installs an ACPI notify handler so userspace can re-read changing telemetry after firmware events.
- Important symbols are the `DPTF_POWER_SHOW` macro, `prochot_confirm_store()` (`PBOK`), `dptf_participant_type()` (`PTYP`), `dptf_power_notify()`, and two sysfs groups selected by participant type: `dptf_power` for platform power (`0x11`) and `dptf_battery` for battery-style telemetry (`0x0C`).
- Integration/risk notes: this is another thin firmware wrapper, but one visible issue is that all show handlers cast `unsigned long long` ACPI values to `int` before printing, which can truncate or sign-wrap larger values; event-to-attribute mapping is also selective, so not every firmware change necessarily gets a matching notification.
