# Research: sources/bpf-next/drivers/xen/xen-pciback/Makefile

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/xen-pciback/Makefile`
- Purpose: build rules for the Xen PCI backend/stub module.
- Important symbols/configuration: both `CONFIG_XEN_PCIDEV_BACKEND` and `CONFIG_XEN_PCIDEV_STUB` select `xen-pciback.o`; object composition includes `pci_stub.o`, `pciback_ops.o`, `xenbus.o`, config-space virtualization files, `vpci.o`, and `passthrough.o`.
- Dependencies/integration: comments document why a single `CONFIG_XEN_PCI_STUB` selector cannot be used and note the mutual exclusivity of backend vs stub configs.
- Risks: build-time only; the main issue is configuration correctness rather than runtime behavior.
- Study notes: this file shows that config-space virtualization and passthrough are integral pieces of the PCI backend, not optional submodules.
