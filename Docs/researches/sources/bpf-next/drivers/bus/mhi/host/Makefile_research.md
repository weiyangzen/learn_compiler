# Research: sources/bpf-next/drivers/bus/mhi/host/Makefile

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/host/Makefile`
- Purpose: build rules for the host-side MHI stack.
- Important symbols/config: host core `mhi.o` is built from `init.o main.o pm.o boot.o`, with optional `debugfs.o`; PCI generic controller builds as `mhi_pci_generic.o` from `pci_generic.o`.
- Dependencies/integration: maps directly to the Kconfig symbols from the host subtree.
- Study notes: `boot.o` is part of the core object, so firmware-loading support is not PCI-specific.
