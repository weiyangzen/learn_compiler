# Research: sources/bpf-next/drivers/pci/endpoint/pci-epc-mem.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/endpoint/pci-epc-mem.c`
- Purpose: allocator for EPC outbound address windows, supporting one or multiple controller memory windows and handing EPFs aligned physical/virtual mappings.
- Important symbols/config: `pci_epc_multi_mem_init()`, `pci_epc_mem_init()/exit()`, `pci_epc_mem_alloc_addr()`, `pci_epc_mem_free_addr()`, and internal `struct pci_epc_mem` bitmaps keyed by each window’s `phys_base`, `size`, and `page_size`.
- Dependencies/integration: used by higher-level helpers like `pci_epc_mem_map()` and by endpoint functions that need outbound window backing for RC-visible mappings or NTB peer memory.
- Risks/study notes: allocation is first-fit per window with bitmap regions, so fragmentation and large-order failures are possible even when total free space remains; each allocation ioremaps the chosen region independently, so correct free size and matching `phys_addr` are required to release the right bitmap region.
