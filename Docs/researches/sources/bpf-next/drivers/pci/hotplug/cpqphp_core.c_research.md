# Research: sources/bpf-next/drivers/pci/hotplug/cpqphp_core.c

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpqphp_core.c`
- Purpose: top-level Compaq hotplug driver probe/init/teardown, SMBIOS discovery, controller capability detection, slot registration, and core sysfs hotplug op wiring.
- Important symbols/config: module params `power_mode`, `debug`; driver globals `cpqhp_debug`, `cpqhp_legacy_mode`, `cpqhp_ctrl_list`, `cpqhp_slot_list`, `cpqhp_routing_table`; `cpqhpc_probe()`; `ctrl_slot_setup()`.
- Integration role: probes PCI hotplug controller devices by class, classifies vendor/subsystem capability variants, maps controller MMIO, loads SMBIOS/ROM/NVRAM state, computes slot numbering, registers `hotplug_slot` objects, and enables controller interrupts.
- Dependencies: `cpqphp.h` helpers, `cpqphp_nvram.h`, IRQ routing table APIs, PCI driver core, SMBIOS data read directly from ROM, and `cpqhp_event_start_thread()` from `cpqphp_ctrl.c`.
- Risks: extensive firmware and platform assumptions, direct ROM scanning/ioremap, heavy use of copied `pci_bus` state, large probe function with many failure paths, and no visible modern hotplug core abstractions. Some cleanup labels appear brittle.
- Study notes: this file explains platform discovery and capability mode selection. For runtime behavior after probe, switch to `cpqphp_ctrl.c`.
