# Research: sources/bpf-next/drivers/pci/controller/pci-host-common.h

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-host-common.h`
- Purpose: Header for the common ECAM host-controller helper API.
- Important symbols: Declares `pci_host_common_probe()`, `pci_host_common_init()`, `pci_host_common_remove()`, and `pci_host_common_ecam_create()`.
- Dependencies: Forward-declares `struct pci_ecam_ops`; implementation lives in `pci-host-common.c`.
- Integration role: Shared interface consumed by generic/simple host drivers.
- Risks: None in-file; it is declarations only.
- Study notes: Useful as the concise surface area for the ECAM helper layer.
