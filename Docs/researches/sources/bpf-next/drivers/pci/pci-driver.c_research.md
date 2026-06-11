# Research: sources/bpf-next/drivers/pci/pci-driver.c

Source group: `group-002959-2c8b6a13e351`
Grouped report: `Docs/researches/groups/group-002959-2c8b6a13e351_research.md`

## `sources/bpf-next/drivers/pci/pci-driver.c`
- Purpose: core PCI bus/driver binding layer, including dynamic IDs, driver matching, probe/remove/shutdown, bus registration, DMA configuration, and default PCI PM integration with the generic driver model.
- Important symbols: dynamic-ID support via `pci_add_dynid()`, `new_id_store()`, `remove_id_store()`; match path `pci_match_device()`; probe pipeline `pci_device_probe()` -> `__pci_device_probe()` -> `pci_call_probe()` -> `local_pci_probe()`; PM callbacks across legacy, system sleep, hibernation, and runtime PM; bus registration via `pci_bus_type` and `pci_driver_init()`.
- Dependencies/config: depends on device core, sysfs driver attrs, runtime PM, suspend/hibernate, CPU hotplug/workqueues, NUMA locality, OF/ACPI DMA helpers, IOMMU default domains, SR-IOV, and optional PCIe port bus registration.
- Integration role: this is the glue between `struct pci_driver` and the Linux driver core. It also supplies default DMA-domain setup, uevents/modalias, VF count reporting, and the full default PM policy for PCI devices unless a driver overrides it.
- Risks/study notes: probe treats positive return values as success with a warning, so buggy drivers can silently bind; dynamic-ID sysfs validation allows only existing `driver_data` values from the static table; PM logic relies on careful `state_saved`, `current_state`, and `skip_bus_pm` invariants; NUMA-aware probing uses a dedicated workqueue and special-cases VFs to avoid nested `work_on_cpu()` behavior.
