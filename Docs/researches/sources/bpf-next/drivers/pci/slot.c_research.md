# Research: sources/bpf-next/drivers/pci/slot.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/slot.c`
- Purpose: sysfs-backed physical PCI slot object management under `/sys/bus/pci/slots`.
- Important symbols:
  - `pci_slots_kset`: global slot kset exported for other PCI code.
  - sysfs attributes: `address`, `max_bus_speed`, `cur_bus_speed`.
  - `make_slot_name()`: resolves duplicate firmware/user slot names by appending `-N`.
  - `pci_create_slot()`: creates or reuses a `struct pci_slot`, supports placeholder slots (`slot_nr == -1`) and bus-wide slots (`PCI_SLOT_ALL_DEVICES`).
  - `pci_destroy_slot()`: kobject refcount drop.
  - `pci_dev_assign_slot()`: attaches matching devices on a bus to an existing slot object.
- Dependencies: kobject/sysfs infrastructure, `pci_bus_sem` for safe device list updates, `pci_slot_mutex`, and PCI bus speed string helpers.
- Integration role: common slot abstraction for hotplug and platform/firmware slot naming, with stable sysfs ABI.
- Risks:
  - Slot naming must remain ABI-stable; duplicate-name handling is deliberate.
  - Placeholder and bus-wide slots have different matching/display semantics than normal device-number slots.
- Study notes: the kobject release path also clears `dev->slot` for matching devices; slot lifetime is not just sysfs bookkeeping.
