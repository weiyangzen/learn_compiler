## `sources/bpf-next/drivers/pci/hotplug/acpiphp_core.c`
- Purpose: top-level ACPI PCI hotplug driver entrypoints exposed to the generic `pci_hotplug` core; mostly adapts `struct hotplug_slot_ops` to ACPIPHP internals.
- Important symbols: global module param `acpiphp_disabled`; global `attention_info`; exported `acpiphp_register_attention()` / `acpiphp_unregister_attention()`; slot ops `enable_slot`, `disable_slot`, `set/get_attention_status`, `get_power/latch/adapter_status`.
- Dependencies: Linux PCI hotplug core (`pci_hp_register`, `pci_hp_deregister`), ACPI PHP internals from `acpiphp.h`, and optional platform LED provider via `struct acpiphp_attention_info`.
- Integration role: creates per-slot `struct slot`, binds it to `struct acpiphp_slot`, registers user-visible slot names from `_SUN`/fallback numeric IDs, and delegates real hotplug actions to `acpiphp_enable_slot()` / `acpiphp_disable_slot()`.
- Risks: `attention_info` is a single global callback with minimal coordination; callbacks rely on module refcounting but not stronger synchronization. Power/latch/adapter values are partly synthesized from ACPI `_STA`, explicitly noted as potentially unreliable.
- Study notes: this file is thin glue; most behavior lives in `acpiphp_glue.c` and whatever `acpiphp.h` provides.

## `sources/bpf-next/drivers/pci/hotplug/acpiphp_glue.c`
- Purpose: main ACPIPHP enumeration, ACPI context lifetime, event handling, PCI rescan/remove, and bridge/slot bookkeeping.
- Important symbols: global `bridge_list` + `bridge_mutex`; refcounted `acpiphp_bridge`; ACPI HP context helpers (`acpiphp_init/get/put_context`, `acpiphp_grab_context`); hotplug path `acpiphp_enumerate_slots()`, `acpiphp_remove_slots()`, `acpiphp_enable_slot()`, `acpiphp_disable_slot()`.
- Important ACPI/PCI interactions: evaluates `_ADR`, `_STA`, `_SUN`, `_EJ0`; registers slots only when ejectable/dock-capable and not claimed by native PCIeHP/SHPCHP; handles `ACPI_NOTIFY_BUS_CHECK`, `DEVICE_CHECK`, `EJECT_REQUEST`.
- Integration role: bridges ACPI namespace objects to PCI slot/device numbers, maintains per-function `struct acpiphp_context`, and drives PCI bus scans, bridge sizing, resource assignment, ACPI `_REG`, and `pci_bus_add_devices()`.
- Dependencies: ACPI hotplug context locking APIs, PCI core bridge scan/resource APIs, runtime PM, and `acpiphp_register_hotplug_slot()` from `acpiphp_core.c`.
- Risks: heavy lifetime/concurrency sensitivity around `bridge` and ACPI context refs; stale-device trimming depends on `_STA` correctness and runtime presence checks; mixed ACPI/native-hotplug environments are explicitly special-cased and easy to regress.
- Study notes: this is the core file to understand ACPIPHP semantics; trace `enable_slot()` vs `acpiphp_check_bridge()` for enumeration and `cleanup_bridge()` / `free_bridge()` for teardown.

## `sources/bpf-next/drivers/pci/hotplug/acpiphp_ibm.c`
- Purpose: IBM-specific ACPIPHP extension implementing attention LED control and exporting an ACPI-derived `apci_table` sysfs binary file.
- Important symbols: IBM HIDs `IBM37D0` / `IBM37D4`; ACPI methods `APCI` and `APLS`; `union apci_descriptor`; bin attribute `apci_table`; `ibm_attention_info`.
- Integration role: registers as the sole ACPIPHP attention backend via `acpiphp_register_attention()`, finds the IBM pseudo-device in the ACPI namespace, installs an ACPI notify handler, and exposes concatenated APCI table bytes under `/sys/bus/pci/slots/apci_table`.
- Dependencies: ACPIPHP attention registration API, ACPI namespace walking/evaluation, sysfs binary attributes, and `pci_slots_kset`.
- Risks: APCI parsing trusts firmware-provided variable-length buffers and descriptor layout; `ibm_read_apci_table()` only supports whole-file reads from offset 0; LED state inference is firmware-specific bit decoding.
- Study notes: firmware ABI is central here. The key research path is `ibm_get_table_from_acpi()` plus how slot numbers map to IBM `slot_id` via the APCI table.

## `sources/bpf-next/drivers/pci/hotplug/cpci_hotplug.h`
- Purpose: shared ABI/header for CompactPCI hotplug core and board/controller drivers.
- Important symbols: PICMG 2.1 hot-swap CSR bit definitions (`HS_CSR_*`); core `struct slot`; controller registration interface `struct cpci_hp_controller` and `struct cpci_hp_controller_ops`; exported lifecycle APIs `cpci_hp_register_*`, `cpci_hp_start/stop`.
- Integration role: defines the contract between platform-specific controller drivers (`cpcihp_generic`, `cpcihp_zt5550`) and the shared CompactPCI core.
- Dependencies: Linux PCI and `pci_hotplug` core.
- Risks: `struct slot` stores live `pci_dev *` and hotplug state bits with little encapsulation, so users of this header must obey core locking expectations from implementation files.
- Study notes: treat this as the public internal interface; the most important runtime invariants are the slot/controller callbacks and the meaning of `adapter_status`, `latch_status`, and `extracting`.

## `sources/bpf-next/drivers/pci/hotplug/cpci_hotplug_core.c`
- Purpose: generic CompactPCI hotplug state machine, slot registry, interrupt/polling worker threads, and `hotplug_slot_ops`.
- Important symbols: global slot list under `list_rwsem`; `controller`; worker threads `event_thread()` / `poll_thread()`; slot ops for power/attention/latch/adapter status; controller registration/start/stop exports.
- Integration role: owns user-visible slot objects, reacts to ENUM events, translates PICMG INS/EXT state into PCI configure/unconfigure actions through `cpci_configure_slot()` / `cpci_unconfigure_slot()`.
- Dependencies: controller ops from board drivers, helper functions from `cpci_hotplug_pci.c`, kernel threads, IRQ subsystem, and `pci_hotplug`.
- Risks: `enable_slot()` stub currently returns 0 and does not actually configure, so operational insertion is driven by event processing rather than direct sysfs enable requests. Thread shutdown and `thread_finished` handling are simple and assume orderly controller lifecycle.
- Study notes: event semantics live in `check_slots()`. That function explains how INS, EXT, and “improperly removed” states are interpreted.

## `sources/bpf-next/drivers/pci/hotplug/cpci_hotplug_pci.c`
- Purpose: CompactPCI PCI-config-space helpers for LED/CSR access and PCI device enumeration/removal.
- Important symbols: hot-swap capability discovery via `PCI_CAP_ID_CHSWP`; helpers `cpci_get_hs_csr`, `cpci_check_and_clear_ins`, `cpci_check_ext`, `cpci_clear_ext`, `cpci_led_on/off`; hotplug actions `cpci_configure_slot()` / `cpci_unconfigure_slot()`.
- Integration role: hardware-neutral PCI-side implementation used by `cpci_hotplug_core.c` after the controller layer detects an event.
- Dependencies: PCI config helpers, `pci_scan_slot`, `pci_hp_add_bridge`, `pci_assign_unassigned_bridge_resources`, `pci_bus_add_devices`, and remove path `pci_stop_and_remove_bus_device`.
- Risks: success/failure conventions are inconsistent across helpers (`0/1` vs `0/-ENODEV`); device discovery assumes slot function 0 is a good anchor; bridge hotplug support is limited to what PCI core scanning can infer.
- Study notes: this file is the right place to inspect actual BAR/bridge enumeration side effects for CompactPCI.

## `sources/bpf-next/drivers/pci/hotplug/cpcihp_generic.c`
- Purpose: generic CompactPCI host controller using a simple port-I/O readable `#ENUM` bit plus a user-specified bridge and slot range.
- Important symbols/config: module params `debug`, `bridge`, `first_slot`, `last_slot`, `port`, `enum_bit`; parser `validate_parameters()`; controller callback `query_enum()`.
- Integration role: minimal platform driver that instantiates `cpci_hp_controller`, finds the subordinate bus below the configured bridge device, registers the bus with the CompactPCI core, and starts polling-mode hotplug management.
- Dependencies: `cpci_hotplug` core APIs, `request_region()` for the port, and PCI lookup `pci_get_domain_bus_and_slot()`.
- Risks: all topology is user-supplied and lightly validated; domain is hardcoded to 0; cleanup path does not release the requested I/O region on some early init failures after `request_region()`.
- Study notes: this is a thin adapter. Its operational semantics are almost entirely inherited from `cpci_hotplug_core.c`.

## `sources/bpf-next/drivers/pci/hotplug/cpcihp_zt5550.c`
- Purpose: Ziatech ZT5550-specific CompactPCI host controller driver with MMIO control registers and optional IRQ-driven ENUM handling.
- Important symbols/config: module params `debug`, `poll`; controller init `zt5550_hc_config()`; IRQ ops `zt5550_hc_enable_irq`, `zt5550_hc_disable_irq`, `zt5550_hc_check_irq`; PCI driver `zt5550_hc_driver`.
- Integration role: discovers the ZT5550 host controller by PCI ID, maps its MMIO region, wires controller ops into the CompactPCI core, finds the DEC 21154 bridge used for the cPCI bus, and manages slots `0x0a` through `0x0f`.
- Dependencies: register definitions from `cpcihp_zt5550.h`, PCI core, IRQ subsystem, and `cpci_hotplug` core.
- Risks: bus topology is board-specific and hardcoded to the DEC 21154 subordinate bus and fixed slot range; `zt5550_hc_cleanup()` never nulls globals, so repeated probing assumptions are fragile.
- Study notes: this file is mostly board discovery and interrupt plumbing; the actual hotplug policy still lives in the shared CompactPCI core.

## `sources/bpf-next/drivers/pci/hotplug/cpcihp_zt5550.h`
- Purpose: register map and constants for the ZT5550 CompactPCI host controller.
- Important symbols: direct register offsets (`CSR_*`), indexed register IDs (`HC_*`, `FAULT_*`, `SERIAL_*`), interrupt mask bits, and the legacy `ENUM_PORT`/`ENUM_MASK`.
- Integration role: hardware definition layer consumed by `cpcihp_zt5550.c`.
- Risks: pure magic-number header; correctness depends entirely on hardware documentation matching these offsets and masks.
- Study notes: useful as the compact hardware ABI reference when reading MMIO accesses in the driver.

## `sources/bpf-next/drivers/pci/hotplug/cpqphp.h`
- Purpose: primary internal header for the Compaq/Intel PCI hotplug driver, defining firmware data layouts, controller/slot/resource structures, constants, and many inline MMIO helpers.
- Important symbols: SMBIOS/ROM/HRT structs; runtime structs `pci_func`, `slot`, `pci_resource`, `controller`, `resource_lists`; controller event codes and slot state enums; inline LED/power/speed helpers; exported cross-file function prototypes.
- ABI-relevant details: packed layouts for SMBIOS, hotplug resource table, and controller registers; direct register-offset enums used for MMIO programming.
- Integration role: central shared contract across `cpqphp_core.c`, `cpqphp_ctrl.c`, and `cpqphp_nvram.c`.
- Risks: many packed firmware/hardware structs and bitfield interpretations; large global surface (`cpqhp_ctrl_list`, `cpqhp_slot_list`, routing table, IRQ defaults) increases coupling.
- Study notes: understanding `struct controller`, `struct pci_func`, and the inline LED/power/status helpers is prerequisite for the rest of the cpqphp code.

## `sources/bpf-next/drivers/pci/hotplug/cpqphp_core.c`
- Purpose: top-level Compaq hotplug driver probe/init/teardown, SMBIOS discovery, controller capability detection, slot registration, and core sysfs hotplug op wiring.
- Important symbols/config: module params `power_mode`, `debug`; driver globals `cpqhp_debug`, `cpqhp_legacy_mode`, `cpqhp_ctrl_list`, `cpqhp_slot_list`, `cpqhp_routing_table`; `cpqhpc_probe()`; `ctrl_slot_setup()`.
- Integration role: probes PCI hotplug controller devices by class, classifies vendor/subsystem capability variants, maps controller MMIO, loads SMBIOS/ROM/NVRAM state, computes slot numbering, registers `hotplug_slot` objects, and enables controller interrupts.
- Dependencies: `cpqphp.h` helpers, `cpqphp_nvram.h`, IRQ routing table APIs, PCI driver core, SMBIOS data read directly from ROM, and `cpqhp_event_start_thread()` from `cpqphp_ctrl.c`.
- Risks: extensive firmware and platform assumptions, direct ROM scanning/ioremap, heavy use of copied `pci_bus` state, large probe function with many failure paths, and no visible modern hotplug core abstractions. Some cleanup labels appear brittle.
- Study notes: this file explains platform discovery and capability mode selection. For runtime behavior after probe, switch to `cpqphp_ctrl.c`.

## `sources/bpf-next/drivers/pci/hotplug/cpqphp_ctrl.c`
- Purpose: Compaq hotplug event engine, interrupt decoding, pushbutton workflow, resource-list management, board add/remove/replacement logic, and low-level PCI configuration for inserted devices.
- Important symbols: `cpqhp_ctrl_intr()`; worker thread `event_thread()`; event decoders `handle_switch_change`, `handle_presence_change`, `handle_power_fault`; board workflows `board_added`, `board_replaced`, `remove_board`; exported `cpqhp_process_SI()` / `cpqhp_process_SS()` / `cpqhp_hardware_test()`.
- Resource management: implements list sort/combine and allocation/splitting helpers (`get_resource`, `get_io_resource`, `get_max_resource`, `do_*_bridge_resource_split`) used to assign bus/IO/memory windows manually.
- Integration role: this is the behavioral core of cpqphp. It consumes controller state from `cpqphp_core.c`, programs MMIO LEDs/power, mutates `pci_func`/resource graphs, and eventually calls into PCI config and Linux device instantiation helpers.
- Dependencies: shared globals and helpers from `cpqphp.h`, kernel thread/timer/waitqueue primitives, PCI config-space access, and other cpqphp resource/config helpers declared in the header.
- Risks: very large hand-rolled hotplug/resource allocator with intricate state transitions; many old-style assumptions about IRQ routing, bus speed switching, and bridge programming; event queue is fixed-size 10 entries with simple rollover; concurrency depends on `crit_sect`, waitqueues, and a single worker thread.
- Study notes: if researching correctness, focus first on `cpqhp_ctrl_intr()`, `cpqhp_process_SI/SS()`, and `configure_new_function()`. Those drive nearly all mutable state.

## `sources/bpf-next/drivers/pci/hotplug/cpqphp_nvram.c`
- Purpose: optional Compaq NVRAM/ROM integration for persisting and restoring hotplug resource availability via BIOS Int15 environment-variable services.
- Important symbols: ROM offsets `ROM_INT15_PHY_ADDR`, EV ops `READ_EV` / `WRITE_EV`; static `evbuffer`; serialized formats `ev_hrt_header` and `ev_hrt_ctrl`; exported `compaq_nvram_init/load/store`.
- Integration role: on load, reconstructs controller resource lists from firmware-stored records; on unload/store, serializes controller resource pools back to the `CQTHPS` environment variable after invalidating old data.
- Dependencies: Compaq ROM signature check, inline assembly BIOS call `access_EV()`, global controller list, and resource list helpers from cpqphp.
- Risks: architecture- and firmware-specific inline asm and real-mode BIOS conventions; fixed 1024-byte buffer; lots of pointer walking with bounds checks but still tight coupling to opaque firmware format.
- Study notes: this file is only relevant when `CONFIG_HOTPLUG_PCI_COMPAQ_NVRAM` is enabled. It is a persistence side channel, not the live hotplug path.

## `sources/bpf-next/drivers/pci/hotplug/cpqphp_nvram.h`
- Purpose: conditional interface wrapper for Compaq NVRAM support.
- Important symbols/config: `CONFIG_HOTPLUG_PCI_COMPAQ_NVRAM`; stubbed inline no-op versions when the feature is disabled; real prototypes otherwise.
- Integration role: lets the core driver call NVRAM hooks unconditionally without `#ifdef` noise in call sites.
- Risks: disabled-config stubs silently suppress persistence behavior, so runtime semantics differ materially by build config.
- Study notes: this header is purely build-time plumbing; the substantive behavior is all in `cpqphp_nvram.c`.
