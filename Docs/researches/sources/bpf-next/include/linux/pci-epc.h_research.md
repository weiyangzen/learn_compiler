# Research: sources/bpf-next/include/linux/pci-epc.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-epc.h`
Purpose: main PCI endpoint controller framework header. Important symbols include `struct pci_epc`, `struct pci_epc_ops`, memory window abstractions (`pci_epc_mem*`, `struct pci_epc_map`), BAR description/features (`pci_epc_bar_desc`, `pci_epc_features`), interface type enum, and the large operation set for BAR/MSI/MSI-X/address mapping/link notifications. Dependencies include `pci-epf.h`, configfs, device core, module ownership, and endpoint memory management; integration role is the controller-side half of Linux PCI endpoint mode, coordinating EPC drivers with EPF function drivers. Risks/study notes: the API mixes control-plane events, config-space programming, and inbound aperture management; many semantics are per-function/per-vfunction, and feature bits like `dynamic_inbound_mapping` or `subrange_mapping` materially change what EPFs may assume.
