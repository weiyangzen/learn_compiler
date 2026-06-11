# Research: sources/bpf-next/tools/include/linux/pci_ids.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/pci_ids.h`
Purpose: large shared constant database of PCI class, vendor, subsystem, and device IDs. Important symbols: thousands of `PCI_CLASS_*`, `PCI_VENDOR_ID_*`, and `PCI_DEVICE_ID_*` defines, manually curated and intended for use across multiple drivers/tools. Integration role: this is ABI/reference data rather than logic, enabling symbolic decoding and matching without duplicating IDs elsewhere. Risk/study note: maintenance burden is high, duplicates/aliases exist by design, and any stale IDs directly degrade decode/match coverage.
