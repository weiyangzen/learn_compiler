# Research: sources/bpf-next/include/linux/pci_ids.h

Source group: `group-003796-f0493b2b8916`
Grouped report: `Docs/researches/groups/group-003796-f0493b2b8916_research.md`

## `sources/bpf-next/include/linux/pci_ids.h`
Shared constant table for PCI class codes plus vendor/device/subsystem IDs. It is a pure preprocessor registry, not executable logic.

- Important symbols/configuration:
  - Class code constants such as `PCI_BASE_CLASS_DISPLAY`, `PCI_CLASS_STORAGE_SATA_AHCI`, `PCI_CLASS_SYSTEM_PCI_HOTPLUG`, `PCI_CLASS_MEMORY_CXL`.
  - Vendor/device/subvendor/subdevice IDs, e.g. `PCI_VENDOR_ID_INTEL`, `PCI_VENDOR_ID_ALIBABA`, `PCI_VENDOR_ID_CXL`, many `PCI_DEVICE_ID_*` entries.
  - File comment sets maintenance policy: only add entries shared between multiple drivers, and keep numeric sort order.

- Dependencies:
  - No functional dependencies beyond standard preprocessing; consumed by many drivers and helpers such as PCI ID tables and capability/vendor matching.

- Integration role:
  - Normalizes shared numeric identifiers across the tree so drivers can build portable `pci_device_id` tables and vendor-specific feature checks without duplicating literals.
  - Also feeds non-driver helpers, e.g. `pcie-dwc.h` uses vendor IDs from here.

- Risks:
  - This is only a shared subset, not exhaustive hardware coverage; absence of an ID here does not mean kernel support is absent.
  - Duplicate aliases are explicit in places (`PCI_VENDOR_ID_FREESCALE` / `PCI_VENDOR_ID_NXP`, `PCI_VENDOR_ID_CREATIVE` / `PCI_VENDOR_ID_ECTIVA`); consumers must understand semantic aliasing.
  - As a macro-only ABI surface, name collisions or redefinitions would be compile-time disruptive.

- Study notes:
  - For repository study, focus on IDs actually referenced elsewhere; most of the file is catalog data.
  - The class constants are often more structurally important than individual vendor IDs because they drive generic matching logic.
