## `sources/bpf-next/drivers/acpi/sbshc.c`
- Purpose: platform driver for ACPI SMBus host-controller access via the embedded controller; exposes `acpi_smbus_read()`, `acpi_smbus_write()`, and alarm callback registration for other ACPI battery/SBS code.
- Important symbols: `struct acpi_smb_hc` stores EC pointer, register window offset/query bit from `_EC`, waitqueue, mutex, callback, and completion flag; `acpi_smbus_transaction()` programs EC-backed SMBus registers and blocks up to 1s on `hc->done`; `smbus_alarm()` handles EC query notifications, distinguishes transaction completion from SBS alarm events, and dispatches async callbacks for charger/manager/battery addresses.
- Dependencies/integration: depends on `ec_read()/ec_write()`, `acpi_ec_add_query_handler()`, `acpi_evaluate_integer("_EC")`, ACPI companion matching `ACPI0001/ACPI0005`, and protocol/address constants from `sbshc.h`; exported GPL symbols make this a shared low-level service.
- Risks/study notes: most register writes ignore return values after the initial protocol read, so I/O failures can be partially silent; `done` is set only when status is `SMBUS_OK`, so timeout/error completion paths rely on firmware behavior; callback invocation is intentionally deferred with `acpi_os_execute()`, and unregister waits for pending async work with `acpi_os_wait_events_complete()`.

## `sources/bpf-next/drivers/acpi/sbshc.h`
- Purpose: public ACPI SMBus HC interface for in-kernel users.
- Important symbols: protocol enum encodes SMBus operations exactly as controller register values; `enum acpi_sbs_device_addr` defines known SBS slave IDs used by alarm filtering; `smbus_alarm_callback` is the callback ABI.
- Dependencies/integration: forward-declares `struct acpi_smb_hc` and exports function prototypes implemented in `sbshc.c`; uses kernel `u8`-typed arguments, so consumers are expected to include normal kernel integer headers transitively.
- Risks/study notes: interface is thin and assumes callers know which protocols are read vs write and how large `data` buffers must be; no struct definition means controller lifetime is owned entirely by the driver.

## `sources/bpf-next/drivers/acpi/scan.c`
- Purpose: core ACPI namespace scanner/enumerator; turns ACPICA handles into `struct acpi_device` objects, tracks dependencies, handles hotplug/eject/offline flows, and performs default enumeration into platform/auxiliary devices.
- Important symbols/configuration: global lists/locks (`acpi_dep_list`, `acpi_scan_handlers_list`, `acpi_bus_id_list`, `acpi_wakeup_device_list`); `acpi_add_single_object()` creates and initializes `acpi_device`; `acpi_bus_scan()` runs a two-pass enumeration to defer `_DEP` consumers; `acpi_bus_attach()` binds scan handlers/drivers and triggers default enumeration; `acpi_scan_hot_remove()` and related helpers coordinate offline/eject/_OST reporting.
- Dependencies/integration: depends heavily on ACPICA (`acpi_walk_namespace`, `_STA/_DEP/_EJ0/_LCK/_PRW/_CCA`, table access), kernel device core, IOMMU setup, PM/resource helpers, CSI-2/MIPI helpers, dock handling, and hotplug workqueues; other ACPI subsystems register scan handlers through `acpi_scan_add_handler*()`.
- Risks/study notes: concurrency is central here, with separate scan/device/dependency/hotplug locks and async dependency clearing; device objects can be invalidated by setting `handle = INVALID_ACPI_HANDLE` before async deletion; resource reservation for generic system devices is intentionally delayed to `fs_initcall`; special-case heuristics exist for synthetic HIDs, serial-bus child enumeration, SPCR UART hiding, and ignored/honored `_DEP` suppliers.

## `sources/bpf-next/drivers/acpi/sleep.c`
- Purpose: ACPI system sleep/hibernate/poweroff implementation, including suspend-to-RAM, s2idle, S4 hibernation, S5 shutdown, wake-device programming, and platform-specific DMI quirks.
- Important symbols/configuration: `sleep_states[]` caches supported S-states; `acpi_pm_start()/acpi_pm_end()` bracket transitions and hold `acpi_scan_lock`; `acpi_pm_prepare()/acpi_pm_finish()` manage wake devices, GPEs, EC transaction blocking, NVS save/restore, and waking vector; `acpi_suspend_ops`, `acpi_s2idle_ops`, and `acpi_hibernation_ops` register with generic PM; boot/runtime knobs include `acpi_no_s5`, `nvs_nosave`, `nvs_nosave_s3`, `old_suspend_ordering`, and `acpi_sleep_default_s3`.
- Dependencies/integration: tied to ACPICA sleep APIs, EC helpers, wakeup-device lists from scan code, generic suspend/hibernate/sys-off frameworks, syscore, reboot notifier, and DMI matching; exports `acpi_target_system_state()`.
- Risks/study notes: behavior diverges significantly by config (`CONFIG_ACPI_SLEEP`, `CONFIG_SUSPEND`, `CONFIG_HIBERNATION`, `CONFIG_PM_SLEEP`); many correctness paths depend on ordering around `_TTS`, `_PTS` (via `acpi_sleep_prepare()`), GPE disable/reenable, and EC blocking; s2idle wake validation is careful to distinguish real ACPI SCI wake sources from noise and rearm SCI when needed.

## `sources/bpf-next/drivers/acpi/sleep.h`
- Purpose: shared ACPI sleep/wakeup declarations used by other ACPI drivers.
- Important symbols: wake-device control prototypes, exported globals `acpi_wakeup_device_list` and `acpi_device_lock`, s2idle lifecycle hooks, `acpi_sleep_default_s3`, and inline `acpi_set_waking_vector()` wrapper over `acpi_set_firmware_waking_vector()`.
- Dependencies/integration: bridges sleep code with scan/device code and any subsystem needing ACPI wake-device coordination or s2idle hooks.
- Risks/study notes: header intentionally exposes global synchronization/state from the core ACPI PM path; `acpi_sleep_default_s3` becomes a constant macro when ACPI sleep is disabled.

## `sources/bpf-next/drivers/acpi/spcr.c`
- Purpose: parses the ACPI SPCR table and converts it into Linux console/earlycon registration parameters.
- Important symbols/configuration: `acpi_parse_spcr()` derives UART driver name, I/O type, base address, and baud rate from SPCR fields; `qdf2400_erratum_44_present()` and `xgene_8250_erratum_present()` detect firmware/platform errata and alter console selection or access width handling; exported global `qdf2400_e44_present` is consumed by the UART driver side.
- Dependencies/integration: uses ACPI table retrieval, serial/console core (`setup_earlycon`, `add_preferred_console`), and architecture init code is expected to call this early once ACPI is selected.
- Risks/study notes: unsupported `interface_type` or bad baud/access-width encodings cause silent fallback or `-ENOENT`; `opts` is static and reused; SPCR revision >= 4 precise baud takes precedence, otherwise older enumerated baud codes are mapped.

## `sources/bpf-next/drivers/acpi/sysfs.c`
- Purpose: builds ACPI-facing sysfs and module-parameter interfaces for debugging, ACPI table exposure, interrupt statistics, hotplug profiles, and basic firmware metadata.
- Important symbols/configuration: debug parameter callbacks for `debug_layer`, `debug_level`, `trace_*`; table sysfs objects via `acpi_table_attr` and `acpi_sysfs_table_handler()`; raw data exposure for BERT/CCEL regions through `acpi_data_attr`; interrupt stats machinery (`all_counters`, `counter_show()/counter_set()`, global event handler, `acpi_mask_gpe=` boot param); hotplug profile kobjects exposing per-handler `enabled`.
- Dependencies/integration: depends on `acpi_kobj`, ACPICA table/event APIs, sysfs/kobject/bin_attribute infrastructure, and `acpi_scan_hotplug_enabled()` from scan code.
- Risks/study notes: several sysfs nodes have operational side effects such as enabling/disabling/masking GPEs or fixed events; interrupt counters are dynamically sized from `acpi_current_gpe_count`; table-data files map firmware memory directly with `acpi_os_map_iomem()`, so validation is limited to table-reported sizes/addresses.

## `sources/bpf-next/drivers/acpi/tables.c`
- Purpose: early ACPI table discovery, reservation, parsing helpers, APIC/MADT selection, and optional initrd/custom override installation.
- Important symbols/configuration: `initial_tables[]` caches early-discovered tables; `acpi_table_parse*()` helpers wrap ACPICA lookup plus typed subtable parsing; `check_multiple_madt()` honors `acpi_apic_instance`; early params `acpi_apic_instance`, `acpi_force_table_verification`, and `acpi_force_32bit_fadt_addr`; when `CONFIG_ACPI_TABLE_UPGRADE` is enabled, `acpi_table_upgrade()`, `acpi_table_initrd_override()`, and `acpi_table_initrd_scan()` manage initrd-supplied tables.
- Dependencies/integration: used during very early boot before normal device enumeration; depends on memblock/arch reservation, initrd or built-in initramfs access, ACPICA table core, security lockdown, and optional custom DSDT symbols.
- Risks/study notes: table override is explicitly taint-worthy and blocked under lockdown; override matching requires same signature/OEM IDs and strictly newer OEM revision; early checksum verification is configurable because mapping constraints can make strict validation expensive in early boot.

## `sources/bpf-next/drivers/acpi/thermal.c`
- Purpose: ACPI thermal zone driver that reads AML trip points and temperatures, registers with the Linux thermal framework, binds ACPI cooling devices, and handles thermal notifications.
- Important symbols/configuration: `struct acpi_thermal` holds device state, trip cache, work item, and thermal zone handle; module params `act`, `crt`, `tzp`, `off`, `psv` globally override or disable trip behavior; trip discovery uses `_CRT/_HOT/_PSV/_ACx`, device lists from `_PSL/_ALx`, passive control params from `_TC1/_TC2/_TFP/_TSP`; `acpi_thermal_notify()` reacts to temperature/trip/device-change notifications.
- Dependencies/integration: depends on `thermal_lib.c` helpers, Linux thermal zone APIs, ACPI notify handler registration, workqueues, DMI quirk table, and ACPI netlink event generation.
- Risks/study notes: firmware quirks are handled aggressively, including a forced AML evaluation order workaround and Kelvin offset heuristic (`273100` vs `273200`); trip/device changes after initial registration update in-place through thermal framework trip mutation; `thermal_check_count` plus mutex suppress redundant queued updates without losing at least one pending refresh.

## `sources/bpf-next/drivers/acpi/thermal_lib.c`
- Purpose: shared helper library for reading ACPI thermal trip temperatures and converting them into kernel thermal units.
- Important symbols: `acpi_trip_temp()` evaluates a named object and range-checks against hard-coded deci-Kelvin bounds `2180..4480`; low-level exports `acpi_active_trip_temp()`, `acpi_passive_trip_temp()`, `acpi_hot_trip_temp()`, `acpi_critical_trip_temp()` preserve deci-Kelvin/invalid semantics; `thermal_acpi_*` wrappers convert to millicelsius.
- Dependencies/integration: consumed by `thermal.c` and potentially other thermal users; exports both namespace-qualified and plain GPL symbols.
- Risks/study notes: out-of-range firmware values are normalized to `THERMAL_TEMP_INVALID` rather than failing the method call, so callers must distinguish “AML ran but data was bogus” from transport failure.

## `sources/bpf-next/drivers/acpi/tiny-power-button.c`
- Purpose: minimal ACPI power-button driver that turns button events into a signal sent to init instead of the richer standard button stack.
- Important symbols/configuration: module param `power_signal` defaults from `CONFIG_ACPI_TINY_POWER_BUTTON_SIGNAL`; probe installs either a fixed-event handler for fixed power button devices or an ACPI notify handler for namespace devices; event path ultimately calls `kill_cad_pid(power_signal, 1)`.
- Dependencies/integration: matches `ACPI_BUTTON_HID_POWER` and `ACPI_BUTTON_HID_POWERF`, uses ACPICA fixed-event/notify APIs, and waits for async callbacks to flush on remove.
- Risks/study notes: functionality is intentionally tiny and policy-heavy: every event becomes a signal to PID 1; handler defers fixed-event delivery via `acpi_os_execute()` to run in notify context rather than interrupt context.

## `sources/bpf-next/drivers/acpi/utils.c`
- Purpose: general ACPI helper library for object evaluation, package/reference extraction, handle-list utilities, hotplug method wrappers, `_DSM` support, matching/presence queries, logging helpers, and platform-table matching.
- Important symbols: `acpi_extract_package()` is a small typed package decoder driven by a format string; `acpi_evaluate_integer()`, `acpi_evaluate_reference()`, `acpi_execute_simple_method()`, `acpi_evaluate_ej0()/lck()/reg()/ost()` wrap common AML calls; `acpi_handle_list_*()` manage copied handle arrays; `acpi_dev_present()/get_first_match_dev()` walk `acpi_bus_type`; `acpi_check_dsm()` interprets function-0 support bitmaps.
- Dependencies/integration: foundational utility layer used across ACPI core and drivers; relies on ACPICA evaluation APIs, device model lookup, dynamic debug, and globals from scan/sleep code.
- Risks/study notes: several helpers return mixed kernel/ACPICA-style error conventions, so callers must inspect signatures carefully; `acpi_handle_printk()` and debug helpers may allocate and walk namespace paths, so they explicitly degrade in interrupt context; `_DSM` helper accepts arbitrary fourth-argument object types for BIOS compatibility, not just packages.
