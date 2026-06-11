# Research: sources/bpf-next/include/linux/pci-doe.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-doe.h`
Purpose: public interface for PCIe DOE mailboxes and generic DOE request/response exchange. Important symbols are feature IDs (`PCI_DOE_FEATURE_*`), opaque `struct pci_doe_mb`, `pci_find_doe_mailbox()`, and `pci_doe()`. Dependencies are implicit `pci_dev` types from surrounding includes in consumers; integration role is foundational transport for higher-level protocols like CMA or security management. Risks/study notes: request/response framing is size-sensitive and synchronous at this API layer; mailbox discovery is vendor/type specific.
