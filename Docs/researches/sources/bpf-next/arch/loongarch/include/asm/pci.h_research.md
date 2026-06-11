# Research: sources/bpf-next/arch/loongarch/include/asm/pci.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/pci.h`
- Purpose/keys: PCI arch policy constants (`PCIBIOS_MIN_IO/MEM`), `HAVE_PCI_MMAP`, `pcibios_assign_all_busses()`, and `mcfg_addr_init()`.
- Deps/role: bridges generic PCI code with LoongArch MMIO and ECAM setup.
- Risks/notes: intentionally thin; actual topology/resource policy is elsewhere.
