# Research: sources/bpf-next/arch/s390/pci/pci_fixup.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_fixup.c`
Contains a device-specific PCI early fixup for IBM ISM. The only symbol, `zpci_ism_bar_no_mmap()`, marks `pdev->non_mappable_bars = 1` via `DECLARE_PCI_FIXUP_EARLY`; it depends on vendor/device IDs and PCI fixup infrastructure. Integration role is narrowly to stop generic consumers from mmap’ing a special BAR; risk is limited to matching the intended device ID.
