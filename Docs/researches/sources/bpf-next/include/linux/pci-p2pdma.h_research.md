# Research: sources/bpf-next/include/linux/pci-p2pdma.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-p2pdma.h`
Purpose: PCI peer-to-peer DMA support API for providers and clients. Important symbols are `struct p2pdma_provider`, `enum pci_p2pdma_map_type`, provider registration/resource helpers, memory allocation helpers (`pci_alloc_p2pmem`, SGL helpers), topology queries (`pci_p2pdma_distance_many`, `pci_p2pmem_find_many`), and per-page state helpers (`pci_p2pdma_state`, `pci_p2pdma_bus_addr_map`). Dependencies are PCI, scatterlist, and page classification (`is_pci_p2pdma_page()`); integration role is deciding whether transfers use bus addresses, normal DMA mappings, or must be rejected. Risks/study notes: map type semantics are central and easy to misuse, especially the distinction between direct switch-local P2P and host-bridge-traversing but allowed transfers.
