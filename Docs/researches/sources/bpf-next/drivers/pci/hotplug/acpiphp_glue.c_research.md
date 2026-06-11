# Research: sources/bpf-next/drivers/pci/hotplug/acpiphp_glue.c

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/acpiphp_glue.c`
- Purpose: main ACPIPHP enumeration, ACPI context lifetime, event handling, PCI rescan/remove, and bridge/slot bookkeeping.
- Important symbols: global `bridge_list` + `bridge_mutex`; refcounted `acpiphp_bridge`; ACPI HP context helpers (`acpiphp_init/get/put_context`, `acpiphp_grab_context`); hotplug path `acpiphp_enumerate_slots()`, `acpiphp_remove_slots()`, `acpiphp_enable_slot()`, `acpiphp_disable_slot()`.
- Important ACPI/PCI interactions: evaluates `_ADR`, `_STA`, `_SUN`, `_EJ0`; registers slots only when ejectable/dock-capable and not claimed by native PCIeHP/SHPCHP; handles `ACPI_NOTIFY_BUS_CHECK`, `DEVICE_CHECK`, `EJECT_REQUEST`.
- Integration role: bridges ACPI namespace objects to PCI slot/device numbers, maintains per-function `struct acpiphp_context`, and drives PCI bus scans, bridge sizing, resource assignment, ACPI `_REG`, and `pci_bus_add_devices()`.
- Dependencies: ACPI hotplug context locking APIs, PCI core bridge scan/resource APIs, runtime PM, and `acpiphp_register_hotplug_slot()` from `acpiphp_core.c`.
- Risks: heavy lifetime/concurrency sensitivity around `bridge` and ACPI context refs; stale-device trimming depends on `_STA` correctness and runtime presence checks; mixed ACPI/native-hotplug environments are explicitly special-cased and easy to regress.
- Study notes: this is the core file to understand ACPIPHP semantics; trace `enable_slot()` vs `acpiphp_check_bridge()` for enumeration and `cleanup_bridge()` / `free_bridge()` for teardown.
