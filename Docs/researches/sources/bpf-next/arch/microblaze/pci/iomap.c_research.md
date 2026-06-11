# Research: sources/bpf-next/arch/microblaze/pci/iomap.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/microblaze/pci/iomap.c`
Implements MicroBlaze PCI/IO-port virtual-address handling. Main symbols are global `hose_list`, `hose_spinlock`, exported `isa_io_base`, `pcibios_vaddr_is_ioport()`, `pci_proc_domain()`, and `pci_iounmap()`.

The code walks registered `pci_controller` entries to see whether an address falls in a host bridge’s I/O window, and skips `iounmap()` for ISA or PCI I/O-port mappings. Integration role is generic PCI iomap compatibility for this arch. Risk/study point: correctness depends on `hose_list` population elsewhere and on address-range comparisons against `io_base_virt`.
