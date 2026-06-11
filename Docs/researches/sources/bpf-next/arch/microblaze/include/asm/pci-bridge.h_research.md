# Research: sources/bpf-next/arch/microblaze/include/asm/pci-bridge.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/pci-bridge.h`
Purpose: declares MicroBlaze PCI host-bridge abstraction `struct pci_controller` and related helpers. Under `CONFIG_PCI` it exports `hose_list` and `pcibios_vaddr_is_ioport()`, otherwise stubs to false. Integration role is modest because the struct currently models only one IO resource.
