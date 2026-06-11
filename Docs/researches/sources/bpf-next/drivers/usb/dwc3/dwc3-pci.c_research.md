# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-pci.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-pci.c`
- Purpose: PCI glue that creates a synthetic `dwc3` platform device from PCI BAR0/IRQ, adds per-vendor software-node quirks, and handles Intel/AMD platform oddities and PM hooks.
- Key symbols/config: `struct dwc3_pci`; many PCI IDs; software-node property sets for Intel BYT/MRFLD/common and AMD; BYT-specific ULPI refclock enable, GPIO lookup tables, and optional charger-detect mode; Intel BXT/EHL-family `_DSM` PM control via GUID.
- Dependencies/integration: uses PCI core, ACPI companion propagation, GPIO lookup/ACPI GPIO mappings, DMI/ACPI heuristics, runtime/system PM `_DSM` calls, and asynchronous `wakeup_work` to resume the child after PCI runtime resume.
- Risks/study notes: this file is a policy-heavy quirk concentrator; BYT paths modify global GPIO lookup state and rely on firmware heuristics; child DWC3 properties are injected entirely through software nodes, so debugging often requires checking the effective synthesized property set rather than DT/ACPI tables.
