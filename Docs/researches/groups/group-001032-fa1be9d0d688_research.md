## `sources/bpf-next/drivers/acpi/ec.c`
- Purpose: primary ACPI Embedded Controller driver. It owns EC command/data port access, query/event handling, OpRegion servicing, boot-time ECDT/DSDT discovery, runtime IRQ/GPE integration, and suspend/resume behavior.
- Important symbols/config: EC register/status bits (`ACPI_EC_FLAG_*`), command enum (`READ/WRITE/BURST/QUERY`), event clearing modes (`STATUS/QUERY/EVENT`), runtime tunables via module params (`ec_delay`, `ec_max_queries`, `ec_busy_polling`, `ec_polling_guard`, `ec_storm_threshold`, `ec_freeze_events`, `ec_no_wakeup`, `ec_event_clearing`). Core state lives in `struct acpi_ec`, `struct transaction`, `struct acpi_ec_query_handler`, `struct acpi_ec_query`.
- Dependencies: ACPICA APIs for GPEs, OpRegions, `_REG`, `_Qxx`, `_GPE`, `_GLK`, ECDT; low-level port I/O (`inb/outb`); workqueues; DMI quirks; PM hooks; Linux IRQ and platform driver infrastructure. Shared EC types/functions are declared in `internal.h`.
- Integration role: provides exported legacy helpers (`ec_read`, `ec_write`, `ec_transaction`, `ec_get_handle`) and registers the ACPI EC address-space handler so AML OpRegions can transact through this driver. `first_ec` becomes the global EC instance used by other ACPI code and `ec_sys.c`.
- Risks: highly stateful concurrency between IRQ/GPE path, polling path, workqueues, and suspend/resume. Reference-counted flushing/start-stop logic is subtle. Event-clearing timing is firmware-dependent and explicitly quirked. Burst/global-lock usage and manual GPE masking can hide platform bugs or deadlock if sequencing changes.
- Study notes: trace the lifecycle in this order: ECDT/DSDT probe -> `acpi_ec_setup()` -> handler install -> transaction flow (`acpi_ec_transaction*` -> `ec_poll` -> `advance_transaction`) -> query submission (`acpi_ec_submit_query`) -> suspend/resume hooks and DMI quirk paths.

## `sources/bpf-next/drivers/acpi/ec_sys.c`
- Purpose: debugfs-facing EC access shim exposing raw EC state and I/O to userspace for diagnostics.
- Important symbols/config: `write_support` module param gates dangerous writes; `EC_SPACE_SIZE` fixes exposed address space to 256 bytes; file ops are `acpi_ec_read_io` / `acpi_ec_write_io`.
- Dependencies: uses exported `ec_read()` / `ec_write()` from `ec.c`, debugfs, and the global `first_ec`.
- Integration role: creates `/sys/kernel/debug/ec/ec0/` entries (`gpe`, `use_global_lock`, `io`) when an EC exists at module init.
- Risks: write path can corrupt firmware-managed controller state; debugfs metadata currently uses `first_ec` rather than the `ec` argument, so the code is effectively single-EC aware despite the directory naming.
- Study notes: this is a thin facade, not a second EC implementation; behavior depends entirely on `ec.c` transaction semantics.

## `sources/bpf-next/drivers/acpi/event.c`
- Purpose: central ACPI event fanout layer, providing both in-kernel notifier delivery and optional generic netlink multicast to userspace.
- Important symbols/config: blocking notifier head `acpi_chain_head`; exported registration APIs; netlink family `acpi_event_genl_family` with one multicast group and one payload attribute carrying `struct acpi_genl_event`.
- Dependencies: blocking notifier API, genetlink/netlink when `CONFIG_NET`, `struct acpi_bus_event`.
- Integration role: other ACPI subsystems call `acpi_notifier_call_chain()` and/or `acpi_bus_generate_netlink_event()` to surface device-class/bus-id/type/data events.
- Risks: netlink path silently degrades to no-op without `CONFIG_NET`; event payload is small and fixed-shape, so consumers must know class/type conventions externally.
- Study notes: the file is infrastructure only; event production happens elsewhere, notably device-specific ACPI drivers.

## `sources/bpf-next/drivers/acpi/evged.c`
- Purpose: driver for ACPI Generic Event Devices (`ACPI0013`) that map interrupts from `_CRS` to AML event methods.
- Important symbols/config: `struct acpi_ged_device`, `struct acpi_ged_event`; IRQ handler executes `_EVT` or per-GSI `_Exx`/`_Lxx` method chosen from GSI and trigger polarity.
- Dependencies: ACPI resource walking, IRQ request/free, platform driver core.
- Integration role: lets firmware express interrupt-driven platform events entirely in ACPI namespace without bespoke kernel glue.
- Risks: `_CRS` parsing assumes interrupt resources are valid and one interrupt per resource is meaningful; AML execution happens in threaded IRQ context, so buggy firmware can make interrupt handling slow or noisy.
- Study notes: key control flow is `_CRS` walk -> `acpi_ged_request_interrupt()` -> request threaded IRQ -> `acpi_ged_irq_handler()` -> `acpi_execute_simple_method()`.

## `sources/bpf-next/drivers/acpi/fan.h`
- Purpose: shared definitions for ACPI fan support spanning driver, sysfs attributes, and optional hwmon integration.
- Important symbols/config: `ACPI_FAN_DEVICE_IDS`; data carriers `struct acpi_fan_fps`, `struct acpi_fan_fif`, `struct acpi_fan_fst`, `struct acpi_fan`; validators `acpi_fan_speed_valid()` / `acpi_fan_power_valid()`.
- Dependencies: ACPI handles, thermal cooling devices, conditional HWMON support via `IS_REACHABLE(CONFIG_HWMON)`.
- Integration role: common contract for `fan_core.c`, `fan_attr.c`, and `fan_hwmon.c`.
- Risks: validation helpers only reject `>= U32_MAX`; caller still must handle overflow when converting to Linux types/units.
- Study notes: this header exposes the firmware model: `_FIF` capabilities, `_FPS` performance states, `_FST` live status.

## `sources/bpf-next/drivers/acpi/fan_attr.c`
- Purpose: creates sysfs files exposing fan runtime status and ACPI 4 performance state metadata.
- Important symbols/config: `show_state`, `show_fan_speed`, `show_fine_grain_control`; `acpi_fan_create_attributes()` / `acpi_fan_delete_attributes()`.
- Dependencies: `acpi_fan_get_fst()` from `fan_core.c`; `struct acpi_fan` layout from `fan.h`; sysfs helpers.
- Integration role: optional augmentation used by `fan_core.c` when `_FST` exists, exposing `fan_speed_rpm`, `fine_grain_control`, and per-state `stateN`.
- Risks: presentation logic hardcodes several firmware sentinel interpretations (`0xFFFFFFFF`, bounds like control > 100, trip point > 9). If firmware encodes values differently, output becomes misleading rather than failing.
- Study notes: creation order matters because unwind paths manually remove already-created sysfs files.

## `sources/bpf-next/drivers/acpi/fan_core.c`
- Purpose: main ACPI fan driver. It maps ACPI fan control/status methods to Linux thermal cooling devices, sysfs attributes, notifications, and Microsoft DSM fan extensions.
- Important symbols/config: device IDs from `ACPI_FAN_DEVICE_IDS`; notify code `0x80`; DSM GUID and function IDs; module param `min_trip_distance`; cooling ops (`fan_get_max_state`, `fan_get_cur_state`, `fan_set_cur_state`); ACPI method parsers for `_FST`, `_FIF`, `_FPS`, `_FSL`.
- Dependencies: thermal core, ACPICA method evaluation/extraction, hwmon helper hooks, ACPI netlink event path, platform PM callbacks.
- Integration role: binds ACPI fan devices, optionally supports ACPI 4 fine-grained control/performance states, registers a thermal cooling device, and emits notifications to hwmon and netlink on firmware fan events.
- Risks: firmware interface is loosely validated; malformed `_FIF/_FPS/_FST` returns become `-EINVAL/-EPROTO`. `_FPS` is sorted by speed, so logical state order becomes speed order rather than raw firmware order. DSM trip-point logic assumes Windows-oriented extension semantics and notification behavior.
- Study notes: probe path branches on capabilities: plain ACPI power-state fan vs ACPI 4 fan vs `_FST`/DSM-extended fan. Follow `acpi_fan_probe()` to understand which features appear together.

## `sources/bpf-next/drivers/acpi/fan_hwmon.c`
- Purpose: hwmon frontend for ACPI fans, exposing speed and, when possible, target speed and power.
- Important symbols/config: visibility filter `acpi_fan_hwmon_is_visible()`, read callback `acpi_fan_hwmon_read()`, registration helper `devm_acpi_fan_create_hwmon()`.
- Dependencies: hwmon core, `acpi_fan_get_fst()`, `struct acpi_fan`/`struct acpi_fan_fps`, Linux unit conversion via `MICROWATT_PER_MILLIWATT`.
- Integration role: supplements `fan_core.c` with standard hwmon attributes and notification forwarding (`acpi_fan_notify_hwmon`).
- Risks: `fan_target` and power are only valid when current `_FST.control` matches a discrete `_FPS.control`; fine-grained mode intentionally exposes less. Conversion guards overflow, but missing/invalid firmware data maps to device errors.
- Study notes: this layer is read-only; actual control remains via thermal cooling device and `_FSL`.

## `sources/bpf-next/drivers/acpi/glue.c`
- Purpose: generic ACPI-to-physical-device binding layer. It links Linux `struct device` instances to ACPI companions and maintains sysfs linkage.
- Important symbols/config: bus-type registry (`register_acpi_bus_type`, `unregister_acpi_bus_type`), child lookup helpers (`acpi_find_child_device`, `acpi_find_child_by_adr`), bind/unbind helpers (`acpi_bind_one`, `acpi_unbind_one`), notification entrypoints (`acpi_device_notify`, `acpi_device_notify_remove`).
- Dependencies: ACPI scan/device objects, sysfs links, PCI ACPI setup/cleanup, platform MSI domain configuration, custom `acpi_bus_type` match/find/setup callbacks.
- Integration role: central glue used when real kernel devices appear so they can inherit ACPI firmware context, wakeup metadata, handler `bind/unbind` hooks, and cross-links (`physical_node*`, `firmware_node`).
- Risks: ambiguous `_ADR` matching is heuristic-scored because firmware can be inconsistent. Binding takes references on both device and ACPI node; misuse of bind/unbind order leaks refs or stale sysfs links.
- Study notes: the duplicate-_ADR logic in `find_child_checks()` is important; it encodes Linux’s best-effort resolution of broken firmware namespace layouts.

## `sources/bpf-next/drivers/acpi/hed.c`
- Purpose: driver for the ACPI Hardware Error Device (`PNP0C33`), forwarding SCI-based hardware error notifications to kernel listeners.
- Important symbols/config: singleton `hed_handle`; blocking notifier head `acpi_hed_notify_list`; exported register/unregister APIs.
- Dependencies: ACPI device notify handler install/remove, platform driver core, external `<acpi/hed.h>` consumers.
- Integration role: provides a firmware-originated error-notification path used by HEST/GHES-style consumers that rely on ACPI SCI signaling.
- Risks: only one HED is supported; notifier callback receives no payload beyond “something happened,” so consumers must fetch context elsewhere.
- Study notes: logic is intentionally small: probe installs notify handler, callback fans out via blocking notifier chain.

## `sources/bpf-next/drivers/acpi/internal.h`
- Purpose: private ACPI core header for Linux ACPI infrastructure. It declares cross-file init hooks, helpers, private data structures, and feature-gated stubs.
- Important symbols/config: large set of subsystem init prototypes; `struct acpi_ec` and `enum acpi_ec_event_state`; EC public-private bridge APIs; compile-time fallback stubs for many configs; `ACPI_STA_DEFAULT`.
- Dependencies: broad kernel ACPI internals, IDA, PM, PCI, dock, debugfs, MIPI, watchdog, sleep, power resources.
- Integration role: shared contract tying together the ACPI core directory; `ec.c`, `ec_sys.c`, `glue.c`, `mipi-disco-img.c`, `ioapic.c`, and others depend on these declarations.
- Risks: because it is internal-only and wide in scope, structure changes here have high blast radius. `struct acpi_ec` in particular is tightly coupled to `ec.c` locking/workflow assumptions.
- Study notes: use this header as the map of subsystem boundaries and optional build-time feature surfaces inside `drivers/acpi/`.

## `sources/bpf-next/drivers/acpi/ioapic.c`
- Purpose: hotplug-oriented ACPI IOAPIC/IOxAPIC manager for I/O interrupt controllers discovered after boot.
- Important symbols/config: `struct acpi_pci_ioapic`; namespace walker `handle_ioapic_add`; exported `acpi_ioapic_add`, `pci_ioapic_remove`, `acpi_ioapic_remove`.
- Dependencies: ACPI namespace walking, `_GSB`, `_CRS`, optional PCI backing device acquisition, global IOMEM resource insertion, low-level ACPI IOAPIC register/unregister helpers.
- Integration role: when new ACPI roots appear, this code discovers interrupt controllers, reserves MMIO/PCI resources, and registers GSIs with the kernel interrupt infrastructure.
- Risks: hotplug only; boot IOAPICs are assumed already handled elsewhere. Resource sourcing is complex because it prefers PCI BAR0 over `_CRS`, and failure cleanup has several branches. Namespace/device duplication is tracked manually in `ioapic_list`.
- Study notes: `acpi_is_ioapic()` requires `_GSB` plus HID `ACPI0009` or `ACPI000A`; that is the key admission filter.

## `sources/bpf-next/drivers/acpi/irq.c`
- Purpose: ACPI GSI/IRQ translation layer, converting ACPI interrupt descriptions into Linux IRQ mappings and fwspecs.
- Important symbols/config: global IRQ model `acpi_irq_model`; dispatcher hooks `acpi_set_irq_model`, `acpi_get_gsi_dispatcher`, `acpi_set_gsi_to_irq_fallback`; mapping APIs `acpi_gsi_to_irq`, `acpi_register_gsi`, `acpi_unregister_gsi`, `acpi_irq_get`, `acpi_irq_get_affinity`, `acpi_irq_create_hierarchy`.
- Dependencies: irqdomain core, ACPI resource parsing, firmware node handles, optional OF-independent domain lookup.
- Integration role: foundational interrupt translation used by ACPI-aware drivers and platform code to resolve `_CRS` IRQ resources or bare GSIs into Linux IRQ numbers.
- Risks: behavior depends on architecture installing a GSI dispatcher; otherwise mappings fail or defer. `_CRS` parsing skips producer extended IRQs and relies on firmware node resolution from resource sources, so bad AML descriptions surface as lookup failure.
- Study notes: the key parser is `acpi_irq_parse_one()`, which flattens multiple IRQ/extended-IRQ resources into a single indexed view.

## `sources/bpf-next/drivers/acpi/mipi-disco-img.c`
- Purpose: ACPI 6.5 / MIPI DisCo for Imaging support that converts CSI-2 `_CRS` serial bus resources plus `_DSD` properties into software-node graph metadata usable by media drivers.
- Important symbols/config: temporary graph objects `struct crs_csi2` / `struct crs_csi2_connection`; discovery/init/cleanup entrypoints `acpi_mipi_check_crs_csi2`, `acpi_mipi_scan_crs_csi2`, `acpi_mipi_init_crs_csi2_swnodes`, `acpi_mipi_crs_csi2_cleanup`; x86 quirk helper `acpi_graph_ignore_port`.
- Dependencies: ACPI resource walking and attached data, software nodes, generic fwnode property API, V4L2 fwnode bus types, DMI/CPU quirks on x86.
- Integration role: bridges ACPI camera topology into the same graph-style endpoint model used elsewhere in Linux, including lane, clock, polarity, link-frequency, and remote-endpoint data.
- Risks: very allocation- and topology-sensitive. It stages temporary objects across multiple passes, so ordering matters. Remote endpoints may exist before enumerated `acpi_device`s, requiring deferred completion. Property count/overflow guards are present, but missing or malformed firmware data degrades graph completeness.
- Study notes: read it in four passes: `_CRS` extraction -> global temporary graph building -> software-node memory allocation -> final node/property registration once `acpi_device`s exist. The Dell/IPU6 quirk path only applies on specific x86 systems.

## `sources/bpf-next/drivers/acpi/nfit/Kconfig`
- Purpose: Kconfig surface for the ACPI NFIT/NVDIMM driver and an opt-in debug control for security command payloads.
- Important symbols/config: `CONFIG_ACPI_NFIT` depends on 64-bit physical addresses, block layer, and pmem API; selects `LIBNVDIMM`. `CONFIG_NFIT_SECURITY_DEBUG` depends on `ACPI_NFIT`.
- Dependencies: build-time only; runtime code is elsewhere under `drivers/acpi/nfit/`.
- Integration role: enables ACPI NFIT probing and libnvdimm tree registration, plus optional verbose security debugging.
- Risks: security debug option is explicitly sensitive because command payloads may contain clear-text secrets.
- Study notes: this file tells you NFIT is layered on top of libnvdimm rather than implementing a standalone storage stack.

## `sources/bpf-next/drivers/acpi/nfit/Makefile`
- Purpose: object composition for the NFIT driver.
- Important symbols/config: `nfit.o` is built from `core.o` and `intel.o`, with `mce.o` added only under `CONFIG_X86_MCE`.
- Dependencies: `CONFIG_ACPI_NFIT` gates the entire target; `CONFIG_X86_MCE` adds x86 machine-check integration.
- Integration role: shows NFIT is a multi-object module with a generic core, Intel-specific logic, and optional MCE support.
- Risks: none in logic here, but build composition implies architecture-conditional behavior that matters when tracing runtime features.
- Study notes: use this file as the high-level map before opening NFIT implementation files.
