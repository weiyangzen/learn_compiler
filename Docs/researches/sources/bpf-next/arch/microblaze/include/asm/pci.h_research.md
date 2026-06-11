# Research: sources/bpf-next/arch/microblaze/include/asm/pci.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/pci.h`
Purpose: MicroBlaze PCI arch hooks. It defines min IO/MEM windows, says bus renumbering is off, declares `pci_domain_nr`/`pci_proc_domain`, advertises `HAVE_PCI_MMAP`, and provides a no-op `xilinx_pci_init()`. Mostly policy/config surface rather than implementation.
