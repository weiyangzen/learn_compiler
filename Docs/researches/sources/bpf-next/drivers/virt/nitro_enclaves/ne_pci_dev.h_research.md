# Research: sources/bpf-next/drivers/virt/nitro_enclaves/ne_pci_dev.h

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/nitro_enclaves/ne_pci_dev.h`
- Purpose: Nitro Enclaves PCI protocol/header definitions.
- Important symbols: device IDs/BAR/register offsets, MSI-X vector numbers, `enum ne_pci_dev_cmd_type`, all request/reply payload structs, `struct ne_pci_dev`, `ne_do_request()`, `extern struct pci_driver ne_pci_driver`.
- Integration role: documents the MMIO ABI between guest driver and Nitro hypervisor-backed PCI device.
- Risks/study notes: fixed 240-byte send/receive payload windows constrain request sizes; `struct ne_pci_dev_cmd_reply` multiplexes fields across commands, so callers must interpret fields by command context.
