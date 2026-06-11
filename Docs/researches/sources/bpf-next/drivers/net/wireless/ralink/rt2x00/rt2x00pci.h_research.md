# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00pci.h

Source group: `group-002852-9f3898eb15a0`
Grouped report: `Docs/researches/groups/group-002852-9f3898eb15a0_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00pci.h`
- Purpose: minimal public header for the generic PCI wrapper.
- Important symbols: `rt2x00pci_probe()`, `rt2x00pci_remove()`, and exported PM ops `rt2x00pci_pm_ops`.
- Dependencies: `linux/io.h`, `linux/pci.h`, and rt2x00 core declarations pulled transitively.
- Integration role: included by PCI chip drivers so they can forward `.probe`, `.remove`, and `.driver.pm` to the generic transport wrapper.
- Risks: none in the header itself; it is a thin declaration surface.
- Study notes: this header matters mainly because device drivers like `rt61pci` are intentionally tiny at the module-registration layer and rely on this shared wrapper.
