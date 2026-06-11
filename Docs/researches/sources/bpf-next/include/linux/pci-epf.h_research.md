# Research: sources/bpf-next/include/linux/pci-epf.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-epf.h`
Purpose: main PCI endpoint function framework header. Important symbols are `struct pci_epf`, `struct pci_epf_driver`, `struct pci_epf_ops`, `struct pci_epc_event_ops`, `struct pci_epf_header`, BAR allocation/mapping metadata (`struct pci_epf_bar`, `struct pci_epf_bar_submap`), and registration/bind helpers. Dependencies include configfs, device model, MSI, and PCI core; integration role is the function-side complement to `pci-epc.h`, used by gadget-like endpoint functions and SR-IOV-style virtual endpoint functions. Risks/study notes: the object model is nontrivial because one EPF may bind to primary and secondary EPCs and may also represent PF/VF relationships; BAR submapping support is optional and must match EPC feature reporting.
