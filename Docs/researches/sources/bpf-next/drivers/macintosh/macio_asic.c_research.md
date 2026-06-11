# Research: sources/bpf-next/drivers/macintosh/macio_asic.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/macio_asic.c`
Purpose: core MacIO bus implementation, device enumeration from Open Firmware, and driver/resource management for devices inside Apple MacIO ASICs.

Important symbols/configuration: `macio_bus_type`; `macio_register_driver()` / `macio_unregister_driver()`; resource quirk fixer `macio_resource_quirks()`; enumerator `macio_pci_add_devices()` and per-node builder `macio_add_one_device()`; devres support via `macio_enable_devres()`.

Dependencies: driver core, OF platform/device/resource APIs, PCI integration, IRQ mapping, MacIO arch structures from `asm/macio.h`.

Integration role: registers a custom bus, enumerates OF child nodes under detected MacIO PCI chips, synthesizes `macio_dev` objects, exposes sysfs groups, and provides MMIO reservation helpers for child drivers such as media bay and rack meter.

Risks: many machine-specific resource/IRQ quirks are hardcoded by node name/type; `macio_create_fixup_irq()` appears to populate a resource only when `irq_create_mapping()` returns zero, which looks suspicious; device hot-remove is explicitly unsupported; ordering hack via `macio_on_hold` handles dual-ASIC machines.

Study notes: device names encode bus index, register base, and OF node name; media-bay and ESCC children are recursively added; DMA archdata is copied from the parent PCI device when available.
